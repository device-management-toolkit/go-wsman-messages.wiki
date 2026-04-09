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

Every WS-MAN class lives in its own directory under the appropriate namespace:

| Namespace | Path | Description |
|-----------|------|-------------|
| AMT | `pkg/wsman/amt/<classname>/` | Intel AMT-specific classes |
| CIM | `pkg/wsman/cim/<classname>/` | DMTF CIM standard classes |
| IPS | `pkg/wsman/ips/<classname>/` | Intel IPS-specific classes |

Each directory must contain exactly these files:

| File | Purpose |
|------|---------|
| `service.go` *(or `settings.go`, `element.go` — matches the exported Go type name)* | Service struct definition and custom method implementations |
| `types.go` | Input and output struct definitions, and type aliases |
| `decoder.go` | Class name constants, enums, and `String()` decoders |
| `decoder_test.go` | Unit tests for all `String()` methods |
| `marshal.go` | `JSON()` and `YAML()` serialization methods on `Response` |
| `<name>_test.go` | Table-driven integration-style unit tests for all operations |

---

## 2. File Header

Every `.go` file in the repository must start with the Apache 2.0 copyright header:

```go
/*********************************************************************
 * Copyright (c) Intel Corporation 2023
 * SPDX-License-Identifier: Apache-2.0
 **********************************************************************/
```

The primary service file also requires a package-level doc comment describing what the class facilitates:

```go
// Package alarmclock facilitates communication with Intel® AMT devices to set an alarm time
// to turn the host computer system on. Setting an alarm time is done by calling "AddAlarm" method.
package alarmclock
```

---

## 3. Service Struct and Constructor

Services embed the generic `base.WSManService[Response]`, which automatically provides `Get`, `Enumerate`, `Pull`, `Put`, and `Delete` operations. There is no need to re-implement these.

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

Only add methods to the service file for operations **beyond** the standard CRUD set (e.g. `AddAlarm`, `ReadRecords`).

---

## 4. Types (`types.go`)

Organize the file into clearly marked `// INPUTS` and `// OUTPUTS` sections.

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

Use a table-driven test with a shared `wsmantesting.MockClient`. All test cases live inside a single `t.Run()` block:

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
    ClassName           classname.Service
}
```

### Step 3 — Initialize in `NewMessages()`

```go
func NewMessages(client client.WSMan) Messages {
    // ...
    m.ClassName = classname.NewServiceWithClient(wsmanMessageCreator, client)
    return m
}
```

The `wsman.Messages` top-level struct (at `pkg/wsman/messages.go`) does not need changes — it delegates to the namespace `Messages` structs (`AMT`, `CIM`, `IPS`) which are already wired in.

---

## Quick Reference Checklist

When adding a new WS-MAN class, verify each item:

- [ ] Directory created under the correct namespace (`amt/`, `cim/`, or `ips/`)
- [ ] `service.go` (or `settings.go` / `element.go`) with `New<Name>WithClient` constructor
- [ ] `types.go` with `Response`, `Body`, `PullResponse`, and class-specific structs
- [ ] `decoder.go` with class name constant and all enum `String()` decoders
- [ ] `decoder_test.go` testing every enum including an out-of-range fallback
- [ ] `marshal.go` with `JSON()` and `YAML()` on `*Response`
- [ ] `<name>_test.go` with `TestJson`, `TestYaml`, and table-driven operation tests
- [ ] XML fixture files in `pkg/wsman/wsmantesting/responses/<namespace>/<classname>/`
- [ ] Class registered in the namespace `messages.go` struct and `NewMessages()`
- [ ] Apache 2.0 copyright header on every `.go` file
