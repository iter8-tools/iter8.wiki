Iter8's `gen-load-and-collect-metrics` task enables load test for HTTP services and built on top of Fortio. However, while Fortio has a `gRPC` health check capability, it does not have the ability to load test arbitrary gRPC services. The excellent `ghz` project does have this capability. 

This documentation describes the process used to develop the `gen-load-and-collect-metrics-grpc` task which enables load test for gRPC services and built on top of ghz.

## 1. Scaffolding

We will create the logic for `gen-load-and-collect-metrics-grpc` task in a file named `collect-grpc.go`. Create this file in the `base` folder as follows.

```go
package base

import (
	"encoding/json"
	"errors"

	"github.com/go-playground/validator/v10"
	log "github.com/iter8-tools/iter8/base/log"
)

// collectgRPCInputs contain the inputs to this task.
type collectgRPCInputs struct {
}

const (
	// CollectGPRCTaskName is the name of this task which performs load generation and metrics collection for gRPC services.
	CollectGPRCTaskName = "gen-load-and-collect-metrics-grpc"
)

// collectGRPCTask enables load testing of gRPC services.
type collectGRPCTask struct {
	taskMeta
	With collectgRPCInputs `json:"with" yaml:"with" validate:"required"`
}

// MakeCollectGRPC constructs a CollectGRPCTask out of a collect grpc task spec
func MakeCollectGRPC(t *TaskSpec) (Task, error) {
	if *t.Task != CollectGPRCTaskName {
		return nil, errors.New("task need to be " + CollectGPRCTaskName)
	}
	var err error
	var jsonBytes []byte
	var bt Task
	// convert t to jsonBytes
	jsonBytes, err = json.Marshal(t)
	// convert jsonString to CollectTask
	if err == nil {
		ct := &collectGRPCTask{}
		err = json.Unmarshal(jsonBytes, &ct)
		if err != nil {
			log.Logger.WithStackTrace(err.Error()).Error("invalid collect grpc task specification")
			return nil, err
		}

		// validate enablese validation of grpc task specifications
		validate := validator.New()
		// returns nil or ValidationErrors ( []FieldError )
		validate.RegisterValidation("notallnil", notAllNil)

		err = validate.Struct(ct)
		if err != nil {
			log.Logger.WithStackTrace(err.Error()).Error("invalid collect grpc task specification")
			return nil, err
		}

		bt = ct
	}
	return bt, err
}

// initializeDefaults sets default values for the collect task
func (t *collectGRPCTask) initializeDefaults() {
}

// GetName returns the name of the collect grpc task
func (t *collectGRPCTask) GetName() string {
	return CollectGPRCTaskName
}

// Run executes this task
func (t *collectGRPCTask) Run(exp *Experiment) error {
	t.initializeDefaults()
	return errors.New("not implemented")
}
```

At this point, the above file is mostly stubbed, and the collectGRPCTask is unimplemented. However, the fact that we have a valid task definition, which we can use to make progress.

## 2. Task building

The `basecli/experiment.go` has an experiment method called `buildTasks()` which builds various tasks within the experiment from the YAML spec of the experiment. We will extend it as follows to build the newly defined task above.

```go
// some stuff above
			switch *t.Task {
			case base.CollectTaskName:
				task, err = base.MakeCollect(&t)
				e.tasks = append(e.tasks, task)
			// new stuff in the next three lines
                        case base.CollectGPRCTaskName:
				task, err = base.MakeCollectGRPC(&t)
				e.tasks = append(e.tasks, task)
			case base.AssessTaskName:
				task, err = base.MakeAssess(&t)
				e.tasks = append(e.tasks, task)
			default:
				log.Logger.Error("unknown task: " + *t.Task)
				return errors.New("unknown task: " + *t.Task)
			}
// more stuff below
```

At this point, you have fully defined task. Unfortunately, using this task in an experiment will cause the experiment to fail, since the task is not implemented and its run will result in an error. We will continue with its development as follows.

## 3. Inputs
The struct holding the inputs to this task was stubbed in step 1. It is now time to define the inputs properly. We will define the inputs as follows.

A key thing to remember in this step is to properly document all inputs.

```go
// versionGRPC contains header and url information needed to send requests to each version.
type versionGRPC struct {
	// Call A fully-qualified method name in 'package.Service/method' or 'package.Service.Method' format.
	Call string `json:"call" yaml:"call" validate:"required"`
	// Host gRPC host in the hostname[:port] format.
	Host string `json:"host" yaml:"host" validate:"required"`
}

type collectGRPCInputs struct {
	// Most of the following are fields retained verbatim from runner.Config

	// call settings
	// ProtoURL	URL pointing to the proto buf.
	ProtoURL *string `json:"protoURL,omitempty" yaml:"protoURL,omitempty"`
	// EnableCompression	Enable Gzip compression on requests.
	EnableCompression bool `json:"enable-compression,omitempty" toml:"enable-compression,omitempty" yaml:"enable-compression,omitempty"`

	// load settings
	// RPS	Requests per second (RPS) rate limit for constant load schedule. Default is no rate limit.
	RPS uint `json:"rps" toml:"rps" yaml:"rps"`
	// LoadSchedule	Specifies the load schedule. Options are const, step, or line. Default is const.
	LoadSchedule string `json:"load-schedule" toml:"load-schedule" yaml:"load-schedule" default:"const"`
	// LoadStart	Specifies the RPS load start value for step or line schedules.
	LoadStart uint `json:"load-start" toml:"load-start" yaml:"load-start"`
	// LoadEnd	Specifies the load end value for step or line load schedules.
	LoadEnd uint `json:"load-end" toml:"load-end" yaml:"load-end"`
	// LoadStep	Specifies the load step value or slope value.
	LoadStep int `json:"load-step" toml:"load-step" yaml:"load-step"`
	// LoadStepDuration	Specifies the load step duration value for step load schedule.
	LoadStepDuration runner.Duration `json:"load-step-duration" toml:"load-step-duration" yaml:"load-step-duration"`
	// LoadMaxDuration	Specifies the max load duration value for step or line load schedule.
	LoadMaxDuration runner.Duration `json:"load-max-duration" toml:"load-max-duration" yaml:"load-max-duration"`

	// concurrency settings
	// C	Number of request workers to run concurrently for const concurrency schedule. Default is 50.
	C uint `json:"concurrency" toml:"concurrency" yaml:"concurrency" default:"50"`
	// CSchedule	Concurrency change schedule. Options are const, step, or line. Default is const.
	CSchedule string `json:"concurrency-schedule" toml:"concurrency-schedule" yaml:"concurrency-schedule" default:"const"`
	// CStart	Concurrency start value for step and line concurrency schedules.
	CStart uint `json:"concurrency-start" toml:"concurrency-start" yaml:"concurrency-start" default:"1"`
	// CEnd	Concurrency end value for step and line concurrency schedules.
	CEnd uint `json:"concurrency-end" toml:"concurrency-end" yaml:"concurrency-end" default:"0"`
	// CStep	Concurrency step / slope value for step and line concurrency schedules.
	CStep int `json:"concurrency-step" toml:"concurrency-step" yaml:"concurrency-step" default:"0"`
	// CStepDuration Specifies the concurrency step duration value for step concurrency schedule.
	CStepDuration runner.Duration `json:"concurrency-step-duration" toml:"concurrency-step-duration" yaml:"concurrency-step-duration" default:"0"`
	// CMaxDuration	Specifies the max concurrency adjustment duration value for step or line concurrency schedule.
	CMaxDuration runner.Duration `json:"concurrency-max-duration" toml:"concurrency-max-duration" yaml:"concurrency-max-duration" default:"0"`

	// test settings
	// N	Number of requests to run. Default is 200.
	N uint `json:"total" toml:"total" yaml:"total" default:"200"`
	// Async	Make requests asynchronous as soon as possible. Does not wait for request to finish before sending next one.
	Async bool `json:"async,omitempty" toml:"async,omitempty" yaml:"async,omitempty"`

	// connection settings
	// Connections	Number of connections to use. Concurrency is distributed evenly among all the connections. Default is 1.
	Connections uint `json:"connections" toml:"connections" yaml:"connections" default:"1"`

	// timeout settings
	// Z	Duration of application to send requests. When duration is reached, application stops and exits. If duration is specified, n is ignored. Examples: -z 10s -z 3m.
	Z runner.Duration `json:"duration" toml:"duration" yaml:"duration"`
	//	Maximum duration of application to send requests with n setting respected. If duration is reached before n requests are completed, application stops and exits. Examples: -x 10s -x 3m.
	X runner.Duration `json:"max-duration" toml:"max-duration" yaml:"max-duration"`
	//	Timeout	Timeout for each request. Default is 20s, use 0 for infinite.
	Timeout runner.Duration `json:"timeout" toml:"timeout" yaml:"timeout" default:"20s"`
	//	Connection timeout for the initial connection dial. Default is 10s.
	DialTimeout runner.Duration `json:"connect-timeout" toml:"connect-timeout" yaml:"connect-timeout" default:"10s"`
	//	Keepalive time duration. Only used if present and above 0.
	KeepaliveTime runner.Duration `json:"keepalive" toml:"keepalive" yaml:"keepalive"`

	// Stream settings
	//	SI	Interval for stream requests between message sends.
	SI runner.Duration `json:"stream-interval" toml:"stream-interval" yaml:"stream-interval"`
	// StreamCallDuration	Duration after which client will close the stream in each streaming call.
	StreamCallDuration runner.Duration `json:"stream-call-duration" toml:"stream-call-duration" yaml:"stream-call-duration"`
	// StreamCallCount	Count of messages sent, after which client will close the stream in each streaming call.
	StreamCallCount uint `json:"stream-call-count" toml:"stream-call-count" yaml:"stream-call-count"`
	//	In streaming calls, regenerate and apply call template data on every message send.
	StreamDynamicMessages bool `json:"stream-dynamic-messages" toml:"stream-dynamic-messages" yaml:"stream-dynamic-messages"`

	// data and metadata settings
	// JSONDataURL	URL pointing to JSON data to be sent as part of the call.
	JSONDataURL *string `json:"JSONDataURL,omitempty" yaml:"JSONDataURL,omitempty"`
	// JSONDataStr	Stringified JSON call data.
	JSONDataStr *string `json:"JSONDataStr,omitempty" yaml:"JSONDataStr,omitempty"`
	// BinaryDataURL	URL pointing to call data as serialized binary message or multiple count-prefixed messages.
	BinaryDataURL *string `json:"BinaryDataURL,omitempty" yaml:"BinaryDataURL,omitempty"`
	// MetadataURL	URL pointing to call metadata in JSON format.
	MetadataURL *string `json:"MetadataURL,omitempty" yaml:"MetadataURL,omitempty"`
	// Metadata	Call metadata
	Metadata map[string]string `json:"metadata,omitempty" toml:"metadata,omitempty" yaml:"metadata,omitempty"`
	// ReflectMetaDataURL URL pointing to reflect metadata in JSON format.
	ReflectMetadataURL *string `json:"ReflectMetadataURL,omitempty" yaml:"ReflectMetadataURL,omitempty"`
	// ReflectMetadata	Reflect meta data
	ReflectMetadata map[string]string `json:"reflect-metadata,omitempty" toml:"reflect-metadata,omitempty" yaml:"reflect-metadata,omitempty"`

	// misc settings
	//	CountErrors	Count erroneous (non-OK) resoponses in stats calculations.
	CountErrors bool `json:"count-errors" toml:"count-errors" yaml:"count-errors"`
	// SkipFirst	Skip the first X requests when doing the results tally.
	SkipFirst uint `json:"skipFirst" toml:"skipFirst" yaml:"skipFirst"`
	//	CPUs	Number of cpu cores to use.
	CPUs uint `json:"cpus" toml:"cpus" yaml:"cpus"`

	// VersionInfo is a non-empty list of versionGRPC values.
	VersionInfo []*versionGRPC `json:"versionInfo" yaml:"versionInfo" validate:"required,notallnil"`
}
```

## 4. Implement the `Run` method

Time to implement the run method for this task. We omit the details of some of the other methods/functions that the Run method calls. This is the core logic for the execution of this task.

```go
// Run executes this task
func (t *collectGRPCTask) Run(exp *Experiment) error {
	var err error
	// ToDo: uncomment the following if needed; or remove if not needed
	// t.initializeDefaults()

	if len(t.With.VersionInfo) == 0 {
		log.Logger.Error("collect task must specify info for at least one version")
		return errors.New("collect task must specify info for at least one version")
	}

	// initialize a slice to hold results from the ghz tests
	gr := make([]*runner.Report, len(t.With.VersionInfo))

	// run ghz test for each version sequentially
	for j := range t.With.VersionInfo {
		log.Logger.Trace("initiating ghz for version ", j)
		var data *runner.Report
		var err error
		if t.With.VersionInfo[j] == nil {
			data = nil
		} else {
			data, err = t.resultForVersion(j)
			if err == nil {
				gr[j] = data
			} else {
				return err
			}
		}
	}

	// this task populates insights within the experiment results
	// initialize insights if it is nil
	if exp.Result.Insights == nil {
		exp.Result.InitInsights(len(t.With.VersionInfo))
	}
	in := exp.Result.Insights

	// this task creates metrics
	// hence we will set InsightTypeMetrics
	err = in.setInsightType(InsightTypeMetrics)
	if err != nil {
		return err
	}

	// this task creates metrics of type sample
	// hence, we will set InsightTypeSampleMetrics
	// reports produce visual histograms after seeing this insight type
	err = in.setInsightType(InsightTypeSampleMetrics)
	if err != nil {
		return err
	}

	// populate all the metrics collected by this task
	for i := range t.With.VersionInfo { // for each version
		if gr[i] != nil { // assuming something was collected for this version
			// populate grpc request count
			m := iter8BuiltInPrefix + "/" + gRPCRequestCountMetricName
			mm := MetricMeta{
				Description: "number of gRPC requests sent",
				Type:        CounterMetricType,
			}
			in.addMetricValueAndInfo(m, mm, float64(gr[i].DurationHistogram.Count))

			// populate error count & rate
			val := float64(0)
			for code, count := range fm[i].RetCodes {
				if t.errorCode(code) {
					val += float64(count)
				}
			}

			// populate error count
			m = iter8BuiltInPrefix + "/" + gRPCErrorCountMetricName
			mm = MetricMeta{
				Description: "number of responses that were errors",
				Type:        CounterMetricType,
			}
			in.addMetricValueAndInfo(m, mm, float64(gr[i].DurationHistogram.Count))

			// populate error-rate
			m = iter8BuiltInPrefix + "/" + gRPCErrorRateMetricName
			rc := float64(gr[i].DurationHistogram.Count)
			if rc != 0 {
				mm = MetricMeta{
					Description: "fraction of responses that were errors",
					Type:        GaugeMetricType,
				}
				in.addMetricValueAndInfo(m, mm, float64(gr[i].DurationHistogram.Count))
			}

			// populate latency sample
			m = iter8BuiltInPrefix + "/" + grpcLatencySampleMetricName
			mm = MetricMeta{
				Description: "gRPC Latency Sample",
				Type:        SampleMetricType,
				Units:       StringPointer("msec"),
			}
			lh := latencySample(in.MetricsInfo[m], gr[i].DurationHistogram)
			in.addMetricValueAndInfo(m, mm, lh)
		}
	}
	return nil
}
```