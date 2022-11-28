This project uses [GoogleTest](https://google.github.io/googletest/) to implement unit tests. 

To write a test, use the `TEST()` macro to define a test, then use an assertion to test function behaviour: 
```
int Add(int x, int y) {
  return x + y;
}

TEST(TestAdd, AddInts) {
  int expected = 2;
  int actual = Add(1, 1);
  EXPECT_EQ(expected, actual);
}
```

You can also do multiple assertions in one test case:
```
TEST(TestAdd, AddPositiveInts) {
  EXPECT_EQ(2, Add(1, 1));
  EXPECT_EQ(3, Add(1, 2));
  EXPECT_EQ(3, Add(2, 1));
  EXPECT_EQ(100, Add(51, 49));
}
```

And also create different test suites for the same function:

```
TEST(TestAdd, AddNegativeInts) {
  EXPECT_EQ(-2, Add(-1, -1));
}

TEST(TestAdd, AddZero) {
  EXPECT_EQ(1, Add(0, 1));
}
```

Code tested for our project includes: 
* Creation of entities
* Addition of components to entities
* Scene serialization to JSON