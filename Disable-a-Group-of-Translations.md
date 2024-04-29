As your configurations grow you might want to disable a group of translations.  

You are not interested in greetings anymore. This is when group comes in handy. 

For each translation we categorize them as groups and disable those when not needed. 

#### Configuration

~~~json
{
  "translations": [
    {
      "group": "Greetings",
      "print": "Alice -> Bob: Hello",
      "patterns": ["Alice", "Bob"]
    },
    {
      "group": "Greetings",
      "print": "Jack -> Bob: Hello",
      "patterns": ["Jack", "Bob"]
    },
    {
      "group": "Important",
      "print": "Alice -> Bob: Important Message",
      "patterns": ["Alice", "Bob", "important"]
    },
  ],
  "disable_group": [
    "Gretings"
  ]
}
~~~

Note that `disable_group` is a list, so you can disable multiple such groups. 

#### Input

~~~
Alice saw Bob and said Hello
Alice called Bob on his phone and said Hello
Jack called Bob on his phone and said Hello
Alice sends an important message to Bob
~~~

#### Output

~~~
Alice -> Bob: Important Message
~~~
