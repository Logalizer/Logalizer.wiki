As your configurations grow you might want to disable certain translation. 

You can set enabled as false. The default value of enabled is true, so you don't have to set it explicitly. 

#### Configuration

~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Bob"],
      "enabled": false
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
~~~

#### Output

~~~
Jack -> Bob: Hello
~~~