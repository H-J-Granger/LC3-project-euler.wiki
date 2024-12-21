## Types

```c
struct div16_t {
  int16_t quot;
  int16_t rem;
};
```



## Arithmetic Operations

```c
// returns R4 + R3. Slower than ADD.
int16_t add16(int16_t R4, int16_t R3);
// returns R4 - R3. 
int16_t sub16(int16_t R4, int16_t R3);
// returns R4 * R3. 
int16_t mul16(int16_t R4, int16_t R3);
// returns R4 / R3. 
int16_t div16(int16_t R4, int16_t R3);
// returns R4 % R3. 
int16_t mod16(int16_t R4, int16_t R3);
// returns -R4.
int16_t neg16(int16_t R4);
// R4->quot = R3 / R2, R4->rem = R3 % R2.
void dvmd16(div16_t *R4, int16_t R3, int16_t R2);
```

## Logical Operations

```c
// returns R4 & R3. Slower than AND.
int16_t and16(int16_t R4, int16_t R3);
// returns R4 | R3. 
int16_t or16(int16_t R4, int16_t R3);
// returns R4 ^ R3. 
int16_t xor16(int16_t R4, int16_t R3);
// returns ~R4. Slower than NOT.
int16_t not16(int16_t R4);

// returns R4 << R3. 
int16_t shl16(int16_t R4, int16_t R3);
// returns R4 >> R3 (logical right shift).
int16_t shr16(int16_t R4, int16_t R3);
// returns R4 >> R3 (arithmetic right shift).
int16_t sar16(int16_t R4, int16_t R3);
```