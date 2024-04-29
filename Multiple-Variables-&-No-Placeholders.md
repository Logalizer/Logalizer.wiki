
Do you remember that we do not have to configure the placeholders like `${1}`, `${2}`?

In this example we will configure multiple variables and omit placeholders. 

#### Configuration 

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Says",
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
Alice -> Bob: Says(10:00 AM, Hello)
Alice -> Bob: Says(2:00 PM, Hi)
~~~

You can see that the values are captured in parenthesis separated by comma.
