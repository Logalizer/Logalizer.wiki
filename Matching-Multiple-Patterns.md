
Patterns takes a list of strings. With multiple patterns we get finer control.
It is ensured that we print only if all the patterns are matching.

#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Hello Bob"],
    },
  ],
}
~~~

#### Input

~~~
Alice saw Bob and said "Hello Bob"
A few hours later
Alice called Bob on his phone and said "Hello Bob"
Jack called Bob on his phone and said "Hello Bob"
~~~

#### Output

~~~
Alice -> Bob: Hello
Alice -> Bob: Hello
~~~
