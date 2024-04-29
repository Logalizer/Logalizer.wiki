
It might happen that the variables comes at the begining or end of a line.

For the below input, lets say we want to capture the time and greeting message (Hello or Hi).
Notice that the variables are not fully surrounded by start and end text, as it appear at the begining or end of the lines.

~~~
10:00 AM: Alice saw Bob and said Hello
A few hours later
2:00 PM: Alice called Bob on his phone and said Hi
~~~

#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Says ${2} at ${1}",
      "patterns": ["Alice", "Bob", "and said"],
      "variables": [
        {
          "startswith": "",
          "endswith": ": "
        }
        {
          "startswith": "said ",
          "endswith": ""
        }
      ]
    }
  ]
}
~~~


#### Input

~~~
10:00 AM: Alice saw Bob and said Hello
A few hours later
2:00 PM: Alice called Bob on his phone and said Hi
~~~

#### Output

~~~
Alice -> Bob: Says Hello at 10:00 AM
Alice -> Bob: Says Hi at 2:00 PM
~~~

#### Summary

If the variable comes at the beginning of a line, then you leave startswith as empty.
If the variable comes at the end of a line, then you leave endswith as empty.

You can configure to capture multiple variables. Did you notice that?