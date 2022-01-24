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

package base

import (
	"errors"

	"github.com/bojand/ghz/runner"
	log "github.com/iter8-tools/iter8/base/log"
)

// collectGRPCInputs holds all the inputs for this task
type collectGRPCInputs struct {
}

const (
	// CollectGPRCTaskName is the name of this task which performs load generation and metrics collection for gRPC services.
	CollectGPRCTaskName = "gen-load-and-collect-metrics-grpc"
)

// collectGRPCTask enables load testing of gRPC services.
type collectGRPCTask struct {
	taskMeta
	With collectGRPCInputs `json:"with" yaml:"with"`
}

// initializeDefaults sets default values for the collect task
func (t *collectGRPCTask) initializeDefaults() {
}

// validate task inputs
func (t *collectGRPCTask) validateInputs() error {
	return nil
}

// Run executes this task
func (t *collectGRPCTask) Run(exp *Experiment) error {
	// 1. validate inputs
	var err error

	err = t.validateInputs()
	if err != nil {
		return err
	}

        // 2. initialize defaults
	t.initializeDefaults()

	// 3. collect raw results from ghz for each version

	// 4. The inputs for this task determine the number of versions participating in the experiment.
	// Hence, init insights with num versions

	// 5. Populate all metrics collected by this task
	return errors.New("not implemented")
}
```

At this point, the above file is mostly stubbed, and the collectGRPCTask is unimplemented. However, we have a valid task definition, which we can use to make progress.

## 2. Building

The `ExperimentSpec` struct has a custom unmarshaller which we will extend as follows.

```go
// some stuff above
                        // the two lines of code we're adding are as follows...
			case CollectGPRCTaskName:
				tsk = &collectGRPCTask{}
// more stuff below
```

At this point, you have fully defined task. Unfortunately, using this task in an experiment will cause the experiment to fail, since the task is not implemented and its run will result in an error. We will continue with its development as follows.

## 3. Inputs
The struct holding the inputs to this task was stubbed in step 1. It is now time to define the inputs properly. We will define the inputs as follows.

A key thing to remember in this step is to properly document all inputs.

Please refer to the `base/collect-grpc.go` file for the inputs (TBD: show marked up code in GitHub)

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

### 4.b) The detailed implementation

Please refer to the `base/collect-grpc.go` file for the detailed implementation (TBD: show marked up code in GitHub)