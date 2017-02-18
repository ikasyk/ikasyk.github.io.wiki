# Geometry

To find out, if two rectangles has intersection:

```c++
bool hasIntersect(Park &p1, Park &p2) {
  return p1.left <= p2.right && p1.right >= p2.left && p1.top >= p2.bottom && p1.bottom <= p2.top;
}
```