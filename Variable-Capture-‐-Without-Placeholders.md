
We can omit the placeholder `${1}`. When we omit, the values are appended to the print in parenthesis E.g. Alice -> Bob: Says`(Hi)`. 

#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Says",
      "patterns": ["Alice", "Bob", "and said"],
      "variables": [
        {
          "startswith": "\"",
          "endswith": " Bob"
        }
      ]
    }
  ]
}
~~~

#### Input

~~~
Alice saw Bob and said "Hello Bob"
A few hours later
Alice called Bob on his phone and said "Hi Bob"
~~~

#### Output

~~~
Alice -> Bob: Says(Hello)
Alice -> Bob: Says(Hi)
~~~
