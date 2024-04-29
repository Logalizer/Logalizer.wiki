Let's say Alice greets with Hi and Hello interchangeably. We could configure two translations. But that's bad, we'll see why.

#### Configuration (Bad)

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Hello Bob"],
    },
    {
      "print": "Alice -> Bob: Hi",
      "patterns": ["Alice", "Hi Bob"],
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
Alice -> Bob: Hello
Alice -> Bob: Hi
~~~

Though this works, what if Alice says "Hola Bob"? 

Hence it is not optimal and doesn't scale well. So, we use variables to capture Hi/Hello.


#### Configuration (Good)

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: ${1}",
      "patterns": ["Alice", "Bob", "and said"],
      "variables": [
        {
          "startswith": "said \"",
          "endswith": " Bob"
        }
      ]
    }
  ]
}
~~~

Here the placeholder `${1}` indicates the value of the variable that is captured. In our case we expect `${1}` to contain `Hi` or `Hello`.

To indicate that we want to capture Hi or Hello we must configure the position where the value comes.

Our input line is, Alice saw Bob and said "Hello Bob". Our variable 'Hi' or 'Hello' comes in-between `said "` and ` Bob`. 

Alice saw Bob and `said "`Hello` Bob"`. So variable configuration looks like this, 

~~~json
{
  "startswith": "said \"",
  "endswith": " Bob"
}
~~~

We escape the double quote with backslash for avoiding syntax errors. 

#### Input

~~~
Alice saw Bob and said "Hello Bob"
A few hours later
Alice called Bob on his phone and said "Hi Bob"
~~~

#### Output

~~~
Alice -> Bob: Hello
Alice -> Bob: Hi
~~~

#### Summary

Values are captured in `${1}`, `${2}`, `${3}` and so on. You can capture multiple variables as it is a list. 

Variables are configured based on their surrounding starting and ending text.
