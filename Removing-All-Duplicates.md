
Let's say we do not want to see any repetition.


#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Bob"],
      "duplicates": "remove_all"
    },
    {
      "print": "Jack -> Bob: Hello",
      "patterns": ["Jack", "Bob"]
    }
  ]
}
~~~

By default, duplicates are allowed. So `"duplicates": "allowed"` is set by default. 

#### Input

~~~
Alice saw Bob and said Hello
Jack called Bob on his phone and said Hello
Alice called Bob on his phone and said Hello
Jack saw Bob and said Hello
Alice called Bob on his phone and said Hello
~~~

#### Output

~~~
Alice -> Bob: Hello
Jack -> Bob: Hello
Jack -> Bob: Hello
~~~

Note that `Alice -> Bob: Hello`, occurs only once at the first occurrence, all the later occurrences are duplicates and are removed. 

If `"duplicates": "remove_all"`, was not configured, then the output would look like this,

~~~
Alice -> Bob: Hello
Jack -> Bob: Hello
Alice -> Bob: Hello
Jack -> Bob: Hello
Alice -> Bob: Hello
~~~
