
In this example, we want to capture the conversation between Alice and Bob. Whenever Alice says, "Hello Bob", we want to draw a sequence from Alice to Bob like this `Alice -> Bob: Hello`

#### Input

~~~
Alice saw Bob and said "Hello Bob"
~~~

#### Output

~~~
Alice -> Bob: Hello
~~~

#### Configuration
~~~json
{
  "translations": [
    {
      "print": "Alice -> Bob: Hello",
      "patterns": ["Hello Bob"],
    },
  ],
}
~~~