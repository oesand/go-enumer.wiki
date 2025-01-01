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
