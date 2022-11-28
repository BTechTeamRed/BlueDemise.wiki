This project uses [GoogleTest](https://google.github.io/googletest/) to implement unit tests. 

To write a test, use the `TEST()` macro to define a test, then use an assertion to test function behaviour: 
```
TEST(TestSuiteName, TestName) {
  EXPECT_EQ(1, 1)
}
```
Code tested for our project includes: 
* Creation of entities
* Addition of components to entities
* Scene serialization to JSON