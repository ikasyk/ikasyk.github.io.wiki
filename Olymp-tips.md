# Geometry

To find out, if two rectangles has intersection:

```c++
bool hasIntersect(Park &p1, Park &p2) {
  return p1.left <= p2.right && p1.right >= p2.left && p1.top >= p2.bottom && p1.bottom <= p2.top;
}
```

# Numbers

Greatest common divisor:

```c++
/* Standard C Function: Greatest Common Divisor */
int gcd(int a, int b) {
  int c;
  while (a != 0) {
     c = a; a = b%a;  b = c;
  }
  return b;
}

/* Recursive Standard C Function: Greatest Common Divisor */
int gcdr(int a, int b) {
  if (a == 0) return b;
  return gcdr(b % a, a);
}
```

Least common multiple:

```c++
int lcm(int a, int b) {
  return a * b / gcd(a, b);
}
```

# Graph Theory

Floyd algorithm:
```java
for (int k = 0; k < n; k++) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            a[i][j] = Math.min(a[i][j], a[i][k] + a[k][j]);
        }
    }
}
```