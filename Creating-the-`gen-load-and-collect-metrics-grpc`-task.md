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
/*
Credit: The inputs for this task, including their JSON/YAML tags and go doc comments are derived from https://github.com/bojand/ghz.
*/

// versionGRPC contains call and host information needed to send gRPC requests to each version.
// this struct holds inputs that is specific to each version
type versionGRPC struct {
	// Call A fully-qualified method name in 'package.Service/method' or 'package.Service.Method' format.
	Call string `json:"call" yaml:"call" validate:"required"`
	// Host gRPC host in the hostname[:port] format.
	Host string `json:"host" yaml:"host" validate:"required"`
}

// collectGRPCInputs holds all the inputs for this task
type collectGRPCInputs struct {
	// even though runner.Config is embedded,
	// many of the fields in runner.Config will not be supported.
	// Refer to iter8.tools documentation for supported fields.
	runner.Config
	// additional settings
	// ProtoURL	URL pointing to the proto buf.
	ProtoURL *string `json:"protoURL,omitempty" yaml:"protoURL,omitempty"`
	// data and metadata settings
	// DataURL	URL pointing to JSON data to be sent as part of the call.
	// This takes precedence over Data.
	DataURL *string `json:"JSONDataURL,omitempty" yaml:"JSONDataURL,omitempty"`
	// BinaryDataURL	URL pointing to call data as serialized binary message or multiple count-prefixed messages.
	BinaryDataURL *string `json:"BinaryDataURL,omitempty" yaml:"BinaryDataURL,omitempty"`
	// MetadataURL	URL pointing to call metadata in JSON format.
	// This takes precedence over Metadata.
	MetadataURL *string `json:"MetadataURL,omitempty" yaml:"MetadataURL,omitempty"`

	// VersionInfo is a non-empty list of versionGRPC values.
	VersionInfo []*versionGRPC `json:"versionInfo" yaml:"versionInfo" validate:"required,notallnil"`
}
```

## 4. Implement the `Run` method

Time to implement the run method for this task. We omit the details of some of the other methods/functions that the Run method calls. We will start by creating an outline of the run method, and then fill in the details.

### 4.a) The outline
```go
// Run executes this task
func (t *collectGRPCTask) Run(exp *Experiment) error {
	// 1. initialize defaults

	// 2. validate input (without going crazy in terms of rules)
	// idea is to check for the most obvious errors here
	// validation also happens at the chart/values level

	// 3. collect raw results from ghz for each version

	// run ghz test for each version sequentially
	// collect ghz report for each version
	// ghz reports will be further processed to populate metrics

	// 4. The inputs for this task determine the number of versions participating in the experiment.
	// Hence, init insights with num versions

	// 5. Populate all metrics collected by this task
	return nil
}
```

### 4.b) The implementation
```go
// Run executes this task
func (t *collectGRPCTask) Run(exp *Experiment) error {
	// 1. initialize defaults
	var err error
	t.initializeDefaults()

	// 2. validate input (without going crazy in terms of rules)
	// idea is to check for the most obvious errors here
	// validation also happens at the chart/values level
	if len(t.With.VersionInfo) == 0 {
		log.Logger.Error("collect task must specify info for at least one version")
		return errors.New("collect task must specify info for at least one version")
	}

	// 3. collect raw results from ghz for each version

	// initialize a slice to hold reports from the ghz tests
	gr := make([]*runner.Report, len(t.With.VersionInfo))

	// run ghz test for each version sequentially
	// collect ghz report for each version
	// ghz reports will be further processed to populate metrics
	for j := range t.With.VersionInfo {
		log.Logger.Trace("initiating ghz for version ", j)
		var data *runner.Report
		var err error
		if t.With.VersionInfo[j] == nil { // nothing to do for this version
			data = nil
		} else {
			// this is where we get the raw ghz data for version j
			data, err = t.resultForVersion(j)
			if err == nil {
				gr[j] = data
			} else {
				return err
			}
		}
	}

	// 4. The inputs for this task determine the number of versions participating in the experiment.
	// Hence, init insights with num versions
	err = exp.Result.initInsightsWithNumVersions(len(t.With.VersionInfo))
	if err != nil {
		return err
	}
	in := exp.Result.Insights

	// 5. Populate all metrics collected by this task
	for i := range t.With.VersionInfo { // for each version
		if gr[i] != nil { // assuming there is some raw ghz result to process for this version
			// populate grpc request count
			// ToDo: This logic breaks for looped experiments. Fix when we get to loops.
			m := iter8BuiltInPrefix + "/" + gRPCRequestCountMetricName
			mm := MetricMeta{
				Description: "number of gRPC requests sent",
				Type:        CounterMetricType,
			}
			in.updateMetric(m, mm, i, float64(gr[i].Count))

			// populate error count & rate
			ec := float64(0)
			for _, count := range gr[i].ErrorDist {
				ec += float64(count)
			}

			// populate count
			// ToDo: This logic breaks for looped experiments. Fix when we get to loops.
			m = iter8BuiltInPrefix + "/" + gRPCErrorCountMetricName
			mm = MetricMeta{
				Description: "number of responses that were errors",
				Type:        CounterMetricType,
			}
			in.updateMetric(m, mm, i, ec)

			// populate rate
			// ToDo: This logic breaks for looped experiments. Fix when we get to loops.
			m = iter8BuiltInPrefix + "/" + gRPCErrorRateMetricName
			rc := float64(gr[i].Count)
			if rc != 0 {
				mm = MetricMeta{
					Description: "fraction of responses that were errors",
					Type:        GaugeMetricType,
				}
				in.updateMetric(m, mm, i, ec/rc)
			}

			// populate latency sample
			m = iter8BuiltInPrefix + "/" + gRPCLatencySampleMetricName
			mm = MetricMeta{
				Description: "gRPC Latency Sample",
				Type:        SampleMetricType,
				Units:       StringPointer("msec"),
			}
			lh := latencySample(gr[i].Details)
			in.updateMetric(m, mm, i, lh)
		}
	}
	return nil
}
```