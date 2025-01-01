## How it works

go-enumer will take a commented type declaration like this:

```go
// enum(pending, running, completed)
type IntStatus int

// enum(pending, running, completed)
type StrStatus string
```

and generate a file with definitions along various optional niceties that you may need:

```go
// IntStatus enum declarations
const (
	IntStatusPending IntStatus = iota
	IntStatusRunning
	IntStatusCompleted
)


func IntStatusNames() []string
func IntStatusFromString(value string) (IntStatus, bool) 

func (en IntStatus) IsValid() bool 
func IntStatusValues() []IntStatus 

func (en IntStatus) String() string 

// StrStatus enum declarations
const (
	StrStatusPending StrStatus = "pending"
	StrStatusRunning StrStatus = "running"
	StrStatusCompleted StrStatus = "completed"
)

func (en StrStatus) IsValid() bool
func StrStatusValues() []StrStatus
func (en StrStatus) String() string
```

## Tags

Generative options are written after `)` either as a word or the parameterized value `key: value`

#### - inverse <sup>[(tag)](#tag_option)</sup>
Swaps the value and the name of enum in the name
<details>
<summary>Example</summary>

Add `inverse` option after `)`

```go
// enum(pending, running, completed) inverse
type Status string
```

and generates values with the name inversion

```go
// Status enum declarations
const (
	PendingStatus Status = "pending"
	RunningStatus Status = "running"
	CompletedStatus Status = "completed"
)
```

</details>

#### - prefix: `[value]` <sup>[(keyed)](#keyed_option)</sup>

Overrides default prefix (enum name) with `[value]`
<details>
<summary>Example</summary>

Example: `prefix: Status`

```go
// enum(pending, running, completed) prefix:Status
type StringStatus string
```

and generates values with the new name prefix in place of the old one

```go
// StringStatus enum declarations
const (
	StatusPending StringStatus = "pending"
	StatusRunning StringStatus = "running"
	StatusCompleted StringStatus = "completed"
)
```
</details>

---

###### <a name="tag_option">- (tag)</a>: Optional parameters are written without a value.

###### <a name="keyed_option">- (keyed)</a>: Significant parameters are written with the value in the format: `key: value`.
