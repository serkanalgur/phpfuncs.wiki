# Abs - Absolute value

```go
func Abs(n float64) float64
```

Original : [https://www.php.net/manual/en/function.abs.php](https://www.php.net/manual/en/function.abs.php)

Returns the absolute value of the number.

## Usage

```go
package main

import (
	"fmt"
	"github.com/serkanalgur/phpfuncs"
)

func main() {
	fmt.Println(phpfuncs.Abs(2))
}

// Expected Result is '2'
```