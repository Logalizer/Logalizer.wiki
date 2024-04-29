In some cases, you might want to translate, but ignore some variants of input lines.

This is done by selectively blacklist an input line, so it is not considered for translation.


#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Bob", "said"]
    },
    {
      "print": "Jack -> Bob: Hello",
      "patterns": ["Jack", "Bob"]
    }
  ],
  "blacklist": [
    "Jack called Bob"
  ]
}
~~~

To configure a blacklist you specify the pattern, here in this case you want to ignore all lines containing "Jack called Bob".

Note that blacklist is a list, so you can blacklist multiple input lines. 

#### Input

~~~
Alice saw Bob and said Hello
Alice called Bob on his phone and said Hello
Jack called Bob on his phone and said Hello
Jack saw Bob and said Hello
~~~

#### Output

~~~
Alice -> Bob: Hello
Alice -> Bob: Hello
Jack -> Bob: Hello
~~~
