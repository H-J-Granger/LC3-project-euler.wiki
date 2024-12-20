## Types

```c
struct div32_t {
  int32_t quot;
  int32_t rem;
};
```



## Arithmetic Operations

### `ADD32`

```c
// *R4 = *R3 + *R2.
void add32(int32_t* R4, const int32_t* R3, const int32_t* R2);
// *R4 = *R3 - *R2.
void sub32(int32_t* R4, const int32_t* R3, const int32_t* R2);
// *R4 = *R3 * *R2.
void mul32(int32_t* R4, const int32_t* R3, const int32_t* R2);
// *R4 = *R3 / *R2.
void div32(int32_t* R4, const int32_t* R3, const int32_t* R2);
// *R4 = *R3 % *R2.
void mod32(int32_t* R4, const int32_t* R3, const int32_t* R2);
// 
void dvmd32(div32_t* R4, const int32_t* R3, const int32_t* R2);
```