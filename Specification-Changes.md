This section documents the changes/extention to the [Lazo Specification v1.0](https://github.com/bazo-blockchain/lazo-specification/releases/download/v1.0/Language.Specification-v1.pdf)

#### 1. No shadowing of function local variables inside sub statement blocks (e.g. if)

*cf. section 4.4.4 Scope*

A local variable identifier should be absolutely unique throughout the whole function. It means redefining the same variable identifer inside `if/else` or `for` statement blocks is not allowed.

```csharp
function void test() {
 int x

 if (true) {
   int x // <-- not allowed
 }

 if(true) {
   int y
 }
 else {
   int y // <-- not allowed
 }
}
```

**Note**: Shadowing contract field variables are, however, allowed in functions.



