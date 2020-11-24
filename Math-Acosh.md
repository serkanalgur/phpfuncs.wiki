# Acosh - Inverse hyperbolic cosine.

```go
func Acosh(n float64) float64
```

Original : [https://www.php.net/manual/en/function.acosh.php](https://www.php.net/manual/en/function.acosh.php)

Returns the inverse hyperbolic cosine of arg, i.e. the value whose hyperbolic cosine is arg.

## Usage

```go
package main

import (
	"fmt"
	"github.com/serkanalgur/phpfuncs"
)

func main() {
	fmt.Println(phpfuncs.Acosh(-1))
}

// Expected Result is '3.141592653589793'
```