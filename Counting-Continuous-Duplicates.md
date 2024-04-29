Let's say we want to count all the continuously occurring repetitions and print the count. 


#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello (Occurrences: ${count} times)",
      "patterns": ["Alice", "Bob"],
      "duplicates": "count_continuous"
    },
    {
      "print": "Jack -> Bob: Hello",
      "patterns": ["Jack", "Bob"]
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
Alice -> Bob: Hello (Occurrences: 2 times)
Jack -> Bob: Hello
Jack -> Bob: Hello
Alice -> Bob: Hello (Occurrences: 1 times)
~~~