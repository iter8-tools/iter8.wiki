Iter8's `gen-load-and-collect-metrics` task enables load test for HTTP services and built on top of Fortio. However, while Fortio has a `gRPC` health check capability, it does not have the ability to load test arbitrary gRPC services. The excellent `ghz` project does have this capability. 

This documentation describes the process used to develop the `gen-load-and-collect-metrics-grpc` task which enables load test for gRPC services and built on top of ghz.

## Scaffolding the task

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

## Making experiment builder aware of this task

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