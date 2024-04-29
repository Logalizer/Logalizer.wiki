Let's say we do not want to see any repetition that occurs back-to-back. 

#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Bob"],
      "duplicates": "remove_continuous"
      ]
    },
    {
      "print": "Jack -> Bob: Hello",
      "patterns": ["Jack", "Bob"]
      ]
    }
  ]
}
~~~

#### Input

~~~
Alice saw Bob and said Hello
Alice called Bob on his phone and said Hello
Jack called Bob on his phone and said Hello
Jack saw Bob and said Hello
Alice called Bob on his phone and said Hello
~~~

#### Output

~~~
Alice -> Bob: Hello
Jack -> Bob: Hello
Jack -> Bob: Hello
Alice -> Bob: Hello
~~~

Only back to back occurances of `Alice -> Bob: Hello` was removed.

If `"duplicates": "remove_continuous"`, was not configured, then the output would look like this,

~~~
Alice -> Bob: Hello
Alice -> Bob: Hello
Jack -> Bob: Hello
Jack -> Bob: Hello
Alice -> Bob: Hello
~~~
