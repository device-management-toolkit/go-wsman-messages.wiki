# Developer Guide: Adding New WS-MAN API Support

This guide describes the coding conventions and patterns to follow when adding support for a new WS-MAN class in this repository.

---

## Table of Contents

1. [Package and Directory Layout](#1-package-and-directory-layout)
2. [File Header](#2-file-header)
3. [Service Struct and Constructor](#3-service-struct-and-constructor)
4. [Types](#4-types-typesgo)
5. [Constants and Decoders](#5-constants-and-decoders-decodergo)
6. [Serialization Helpers](#6-serialization-helpers-marshalgo)
7. [Custom Actions and Methods](#7-custom-actions-and-methods)
8. [Tests](#8-tests)
9. [Response XML Fixtures](#9-response-xml-fixtures)
10. [Registering in the Namespace Messages](#10-registering-in-the-namespace-messages)

---

## 1. Package and Directory Layout

WS-MAN implementations live under namespace directories:

| Namespace | Path | Description |
|-----------|------|-------------|
| AMT | `pkg/wsman/amt/<classname>/` | Intel AMT-specific classes |
| CIM | `pkg/wsman/cim/<classname>/` | DMTF CIM standard classes |
| IPS | `pkg/wsman/ips/<classname>/` | Intel IPS-specific classes |

Directory contents are pattern-based, not rigid. Most packages include these files:

| File | Required | Purpose |
|------|----------|---------|
| `<entity>.go` (for example `service.go`, `settings.go`, `element.go`, `proxyservice.go`) | Yes | Main WS-MAN type and custom operations |
| `types.go` | Usually | Shared input/output type definitions |
| `decoder.go` | Yes | Class constants, enums, and `String()` decoders |
| `marshal.go` | Yes | `JSON()` and `YAML()` helpers on response type(s) |
| `decoder_test.go` | Yes | Unit tests for enum decoders |
| `<name>_test.go` / `service_test.go` | Yes | Operation tests |

Depending on the package, you may also see:

- `validator.go` and `validator_test.go` for request validation and parsing helpers.
- Multiple entity files in one package (for example `boot` has multiple class wrappers).
- Types colocated in entity files instead of `types.go` when that keeps related logic together.

---

## 2. File Header

Every `.go` file in the repository must start with the Apache 2.0 copyright header:

```go
/*********************************************************************
 * Copyright (c) Intel Corporation <YEAR>
 * SPDX-License-Identifier: Apache-2.0
 **********************************************************************/
```

Use the same year convention as nearby files in the package when adding new files.

The primary service file also requires a package-level doc comment describing what the class facilitates:

```go
// Package alarmclock facilitates communication with Intel® AMT devices to set an alarm time
// to turn the host computer system on. Setting an alarm time is done by calling "AddAlarm" method.
package alarmclock
```

---

## 3. Service Struct and Constructor

Services embed the generic `base.WSManService[Response]`, which automatically provides `Get`, `GetByName`, `GetByInstanceID`, `Enumerate`, `Pull`, and `Put`. There is no need to re-implement these.

```go
type Service struct {
    base.WSManService[Response]
}

// NewServiceWithClient instantiates a new <ClassName> service.
func NewServiceWithClient(wsmanMessageCreator *message.WSManMessageCreator, client client.WSMan) Service {
    return Service{
        base.NewService[Response](wsmanMessageCreator, AMTClassName, client),
    }
}
```

**Constructor naming convention:** `New<DescriptiveName>WithClient(wsmanMessageCreator *message.WSManMessageCreator, client client.WSMan) <Type>`

When a class needs `Delete` or `Create`, add explicit wrapper methods in the class file using `Base.Delete(...)` / `Base.Create(...)` with selectors as needed.

Only add methods to the class file for operations beyond the standard embedded operations (e.g. `AddAlarm`, `ReadRecords`, `Delete(handle string)`).

---

## 4. Types (`types.go`)

Prefer clearly marked `// INPUTS` and `// OUTPUTS` sections, whether types are in `types.go` or in the main entity file.

### Response (output) shape

Every class uses the same top-level response envelope:

```go
// OUTPUTS
// Response Types.
type (
    Response struct {
        *client.Message
        XMLName xml.Name       `xml:"Envelope"`
        Header  message.Header `xml:"Header"`
        Body    Body           `xml:"Body"`
    }

    Body struct {
        XMLName           xml.Name `xml:"Body"`
        GetResponse       ClassNameResponse
        EnumerateResponse common.EnumerateResponse
        PullResponse      PullResponse
        // Add additional output types here for custom method responses, e.g.:
        // PutResponse PutResponse
        // AddAlarmOutput AddAlarmOutput
    }

    PullResponse struct {
        XMLName    xml.Name            `xml:"PullResponse"`
        ClassItems []ClassNameResponse `xml:"Items>ClassName"`
    }

    ClassNameResponse struct {
        XMLName xml.Name `xml:"ClassName"`
        Field1  string
        Field2  int
        // ...
    }
)
```

### Input (request) shape for `Put` or custom methods

Use the `h:` namespace attribute pattern so the XML marshaller produces the correct namespace-qualified tags:

```go
// INPUTS
// Request Types.
type (
    ClassNameRequest struct {
        XMLName xml.Name `xml:"h:ClassName"`
        H       string   `xml:"xmlns:h,attr"`
        Field1  string   `xml:"h:Field1,omitempty"`
        Field2  int      `xml:"h:Field2,omitempty"`
    }
)
```

For `Put` requests, if your struct has field `H string \`xml:"xmlns:h,attr"\``, `base.WSManService.Put()` injects the namespace automatically based on class prefix (`AMT_`, `CIM_`, `IPS_`).

For custom method request structs (for example `AddProxyAccessPoint_INPUT`), set `H` explicitly when constructing input values.

---

## 5. Constants and Decoders (`decoder.go`)

### Class name constant

Declare the WS-MAN resource URI segment as a string constant. It must exactly match the class name used in the resource URI:

```go
// INPUTS Constants.
const (
    AMTAlarmClockService string = "AMT_AlarmClockService"
    AddAlarm             string = "AddAlarm"
)
```

### Enum types with `String()` decoders

All integer enum types (return codes, state values, etc.) must:

1. Be declared using `iota` in a `const` block.
2. Have a `var <name>ToString = map[EnumType]string{...}` lookup table.
3. Implement a `String() string` method with a `"Value not found in map"` fallback.

```go
const (
    Success ReturnValue = iota
    InvalidParameter
    NotSupported
)

var returnValueToString = map[ReturnValue]string{
    Success:          "Success",
    InvalidParameter: "Invalid Parameter",
    NotSupported:     "Not Supported",
}

// String returns the string representation of the ReturnValue value.
func (r ReturnValue) String() string {
    if value, exists := returnValueToString[r]; exists {
        return value
    }

    return "Value not found in map"
}
```

---

## 6. Serialization Helpers (`marshal.go`)

Both `JSON()` and `YAML()` marshal the `Body` field only (not the full `Response`), and return an empty string on error:

```go
import (
    "encoding/json"
    "gopkg.in/yaml.v3"
)

// JSON marshals the type into JSON format.
func (r *Response) JSON() string {
    jsonOutput, err := json.Marshal(r.Body)
    if err != nil {
        return ""
    }

    return string(jsonOutput)
}

// YAML marshals the type into YAML format.
func (r *Response) YAML() string {
    yamlOutput, err := yaml.Marshal(r.Body)
    if err != nil {
        return ""
    }

    return string(yamlOutput)
}
```

---

## 7. Custom Actions and Methods

Use the namespace-specific `methods` helper packages — never hand-craft action URL strings.

| Namespace | Action URL helper | Input tag helper |
|-----------|-------------------|------------------|
| AMT | `amt/methods.GenerateAction(className, methodName)` | `amt/methods.GenerateInputMethod(methodName)` |
| CIM | `cim/methods.GenerateAction(className, methodName)` | `cim/methods.GenerateInputMethod(methodName)` |
| IPS | `ips/methods.GenerateAction(className, methodName)` | `ips/methods.GenerateInputMethod(methodName)` |

`RequestStateChange` is also available in each `methods` package for that standard action.

### Custom method implementation pattern

```go
// AddAlarm creates an alarm that would wake the system at a given time.
func (acs Service) AddAlarm(input AlarmClockOccurrence) (response Response, err error) {
    header := acs.Base.WSManMessageCreator.CreateHeader(
        methods.GenerateAction(AMTAlarmClockService, AddAlarm),
        AMTAlarmClockService, nil, "", "",
    )

    // Build body manually for complex XML, or use CreateBody for simple structs:
    // body := acs.Base.WSManMessageCreator.CreateBody(methods.GenerateInputMethod(AddAlarm), AMTAlarmClockService, &inputStruct)

    response = Response{
        Message: &client.Message{
            XMLInput: acs.Base.WSManMessageCreator.CreateXML(header, body),
        },
    }

    err = acs.Base.Execute(response.Message)
    if err != nil {
        return response, err
    }

    err = xml.Unmarshal([]byte(response.XMLOutput), &response)
    if err != nil {
        return response, err
    }

    return response, nil
}
```

---

## 8. Tests

### `<name>_test.go` — Operations test

Use a table-driven test with a shared `wsmantesting.MockClient`. Keep operation cases grouped under a named `t.Run()` block:

```go
func TestPositiveAMT_ClassName(t *testing.T) {
    messageID := 0
    resourceURIBase := wsmantesting.AMTResourceURIBase
    wsmanMessageCreator := message.NewWSManMessageCreator(resourceURIBase)
    client := wsmantesting.MockClient{
        PackageUnderTest: "amt/classname",
    }
    elementUnderTest := NewServiceWithClient(wsmanMessageCreator, &client)

    t.Run("amt_ClassName Tests", func(t *testing.T) {
        tests := []struct {
            name             string
            method           string
            action           string
            body             string
            responseFunc     func() (Response, error)
            expectedResponse interface{}
        }{
            {
                "should create and parse valid ClassName Get call",
                AMTClassName,
                wsmantesting.Get,
                "",
                func() (Response, error) {
                    client.CurrentMessage = wsmantesting.CurrentMessageGet
                    return elementUnderTest.Get()
                },
                Body{ /* expected parsed struct */ },
            },
            // Add Enumerate, Pull, Put, Delete, and custom method cases as applicable
        }

        for _, test := range tests {
            t.Run(test.name, func(t *testing.T) {
                expectedXMLInput := wsmantesting.ExpectedResponse(
                    messageID, resourceURIBase, test.method, test.action, "", test.body,
                )
                messageID++
                response, err := test.responseFunc()
                assert.NoError(t, err)
                assert.Equal(t, expectedXMLInput, response.XMLInput)
                assert.Equal(t, test.expectedResponse, response.Body)
            })
        }
    })
}
```

Add a negative-path companion test (for example `TestNegative...`) that sets `client.CurrentMessage = wsmantesting.CurrentMessageError` and asserts error behavior.

Available `wsmantesting` constants for operations and actions:

| Constant | Value |
|----------|-------|
| `wsmantesting.Get` | `"http://schemas.xmlsoap.org/ws/2004/09/transfer/Get"` |
| `wsmantesting.Enumerate` | `"http://schemas.xmlsoap.org/ws/2004/09/enumeration/Enumerate"` |
| `wsmantesting.Pull` | `"http://schemas.xmlsoap.org/ws/2004/09/enumeration/Pull"` |
| `wsmantesting.Put` | `"http://schemas.xmlsoap.org/ws/2004/09/transfer/Put"` |
| `wsmantesting.Create` | `"http://schemas.xmlsoap.org/ws/2004/09/transfer/Create"` |
| `wsmantesting.Delete` | `"http://schemas.xmlsoap.org/ws/2004/09/transfer/Delete"` |
| `wsmantesting.CurrentMessageGet` | `"Get"` |
| `wsmantesting.CurrentMessageEnumerate` | `"Enumerate"` |
| `wsmantesting.CurrentMessagePull` | `"Pull"` |
| `wsmantesting.CurrentMessagePut` | `"Put"` |
| `wsmantesting.CurrentMessageError` | `"Error"` |

### `decoder_test.go` — Enum string tests

Test every `String()` method, including an out-of-range value to verify the fallback:

```go
func TestReturnValue_String(t *testing.T) {
    tests := []struct {
        state    ReturnValue
        expected string
    }{
        {Success, "Success"},
        {InvalidParameter, "Invalid Parameter"},
        {ReturnValue(999), "Value not found in map"},
    }

    for _, test := range tests {
        result := test.state.String()
        if result != test.expected {
            t.Errorf("Expected %s, but got %s", test.expected, result)
        }
    }
}
```

### JSON/YAML marshal tests (in `<name>_test.go`)

Assert exact serialized output using an empty or minimally populated struct:

```go
func TestJson(t *testing.T) {
    response := Response{
        Body: Body{
            GetResponse: ClassNameResponse{},
        },
    }
    expectedResult := `{"XMLName":...}` // copy from actual output
    result := response.JSON()
    assert.Equal(t, expectedResult, result)
}

func TestYaml(t *testing.T) {
    // same pattern as TestJson
}
```

---

## 9. Response XML Fixtures

The `MockClient` reads response XML from disk, keyed by `PackageUnderTest` and `CurrentMessage` (lowercased). Place fixture files at:

```
pkg/wsman/wsmantesting/responses/<namespace>/<classname>/<operation>.xml
```

**Examples:**

```
pkg/wsman/wsmantesting/responses/amt/alarmclock/get.xml
pkg/wsman/wsmantesting/responses/amt/alarmclock/enumerate.xml
pkg/wsman/wsmantesting/responses/amt/alarmclock/pull.xml
pkg/wsman/wsmantesting/responses/amt/alarmclock/put.xml
```

The `CurrentMessage` string you set in the test (e.g. `wsmantesting.CurrentMessageGet` = `"Get"`) is lowercased automatically to form the filename.

When `CurrentMessage` is `"Error"`, `MockClient` returns an empty payload to exercise negative paths; no `error.xml` fixture is required.

### Capture XML from real firmware first

For fixture quality, prefer XML captured from real firmware over SDK documentation samples.

Recommended flow:

1. Run a one-time integration capture test against AMT firmware.
2. Save `get.xml`, `enumerate.xml`, and `pull.xml` under `pkg/wsman/wsmantesting/responses/<namespace>/<classname>/`.
3. Use `wsmantesting.MockClient` in normal unit tests so CI stays offline and deterministic.

Example integration capture helper (dummy capture test):

```go
//go:build integration

/*********************************************************************
 * Copyright (c) Intel Corporation 2023
 * SPDX-License-Identifier: Apache-2.0
 **********************************************************************/

package wifiportconfiguration_test

import (
    "fmt"
    "os"
    "path/filepath"
    "runtime"
    "testing"

    "github.com/device-management-toolkit/go-wsman-messages/v2/internal/message"
    "github.com/device-management-toolkit/go-wsman-messages/v2/pkg/wsman/amt/wifiportconfiguration"
    "github.com/device-management-toolkit/go-wsman-messages/v2/pkg/wsman/client"
    "github.com/device-management-toolkit/go-wsman-messages/v2/pkg/wsman/wsmantesting"
)

func TestCaptureFirmwareXMLWiFiPortConfigurationService(t *testing.T) {
    params, err := parametersFromEnv()
    if err != nil {
        t.Skipf("capture skipped: %v", err)
    }

    wsmanClient := client.NewWsman(params)
    wsmanMessageCreator := message.NewWSManMessageCreator(wsmantesting.AMTResourceURIBase)
    service := wifiportconfiguration.NewWiFiPortConfigurationServiceWithClient(wsmanMessageCreator, wsmanClient)
    defer wsmanClient.CloseConnection()

    enumerateResponse, err := service.Enumerate()
    if err != nil {
        t.Fatalf("enumerate error: %v", err)
    }

    pullResponse, err := service.Pull(enumerateResponse.Body.EnumerateResponse.EnumerationContext)
    if err != nil {
        t.Fatalf("pull error: %v", err)
    }

    getResponse, err := service.Get()
    if err != nil {
        t.Fatalf("get error: %v", err)
    }

    _, thisFile, _, _ := runtime.Caller(0)
    defaultOutputDir := filepath.Join(
        filepath.Dir(thisFile),
        "..", "..", "..", "wsmantesting", "responses", "amt", "wifiportconfiguration",
    )
    outputDir := envOrDefault("OUTPUT_DIR", defaultOutputDir)

    if err := writeFWXML(outputDir, getResponse.XMLOutput, enumerateResponse.XMLOutput, pullResponse.XMLOutput); err != nil {
        t.Fatalf("write error: %v", err)
    }

    t.Logf("saved get.xml, enumerate.xml, and pull.xml to %s", outputDir)
}

func parametersFromEnv() (client.Parameters, error) {
    target := os.Getenv("AMT_TARGET")
    username := os.Getenv("AMT_USERNAME")
    password := os.Getenv("AMT_PASSWORD")

    if target == "" || username == "" || password == "" {
        return client.Parameters{}, fmt.Errorf("set AMT_TARGET, AMT_USERNAME, and AMT_PASSWORD")
    }

    return client.Parameters{
        Target:            target,
        Username:          username,
        Password:          password,
        UseDigest:         true,
        UseTLS:            true,
        SelfSignedAllowed: true,
        LogAMTMessages:    true,
    }, nil
}

func writeFWXML(outputDir, getXML, enumerateXML, pullXML string) error {
    if err := os.MkdirAll(outputDir, 0o755); err != nil {
        return err
    }

    files := map[string]string{
        "get.xml":       getXML,
        "enumerate.xml": enumerateXML,
        "pull.xml":      pullXML,
    }

    for name, contents := range files {
        path := filepath.Join(outputDir, name)
        if err := os.WriteFile(path, []byte(contents), 0o600); err != nil {
            return err
        }
    }

    return nil
}

func envOrDefault(name, fallback string) string {
    value := os.Getenv(name)
    if value == "" {
        return fallback
    }

    return value
}
```

After capture, switch back to unit tests that use `wsmantesting.MockClient` and committed fixture XML.

---

## 10. Registering in the Namespace Messages

After implementing the package, register it in the parent namespace aggregator.

### Step 1 — Add the import

In `pkg/wsman/amt/messages.go` (or `cim/messages.go`, `ips/messages.go`):

```go
import (
    "github.com/device-management-toolkit/go-wsman-messages/v2/pkg/wsman/amt/classname"
)
```

### Step 2 — Add the field

```go
type Messages struct {
    wsmanMessageCreator *message.WSManMessageCreator
    // existing fields ...
    ClassName           classname.<Type>
}
```

### Step 3 — Initialize in `NewMessages()`

```go
func NewMessages(client client.WSMan) Messages {
    // ...
    m.ClassName = classname.New<Type>WithClient(wsmanMessageCreator, client)
    return m
}
```

The `wsman.Messages` top-level struct (at `pkg/wsman/messages.go`) does not need changes — it delegates to the namespace `Messages` structs (`AMT`, `CIM`, `IPS`) which are already wired in.

---

## Quick Reference Checklist

When adding a new WS-MAN class, verify each item:

- [ ] Directory created under the correct namespace (`amt/`, `cim/`, or `ips/`)
- [ ] Main class file (for example `service.go`, `settings.go`, `proxyservice.go`) with `New<Name>WithClient` constructor
- [ ] Input/output types added (in `types.go` or colocated in class file)
- [ ] `decoder.go` with class name constant and all enum `String()` decoders
- [ ] `decoder_test.go` testing every enum including an out-of-range fallback
- [ ] `marshal.go` with `JSON()` and `YAML()` on relevant response type(s)
- [ ] `<name>_test.go` / `service_test.go` with `TestJson`, `TestYaml`, positive operation tests, and negative-path tests
- [ ] XML fixture files in `pkg/wsman/wsmantesting/responses/<namespace>/<classname>/`
- [ ] Class registered in the namespace `messages.go` struct and `NewMessages()`
- [ ] Apache 2.0 copyright header on every `.go` file
