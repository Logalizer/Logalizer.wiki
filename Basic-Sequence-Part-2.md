Input file typically consists of multiple lines and multiple different inputs. Let's see another example where the same pattern occurs in multiple lines.

With the same configuration from previous example,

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

#### Input

~~~
Alice saw Bob and said "Hello Bob"
A few hours later
Alice called Bob on his phone and said "Hello Bob"
~~~

#### Output

~~~
Alice -> Bob: Hello
Alice -> Bob: Hello
~~~

Since the same pattern `Hello Bob` matches on couple of lines, the same output is printed twice.

Consider another input where there is a problem with the output.

#### Input

~~~
Alice saw Bob and said "Hello Bob"
A few hours later
Alice called Bob on his phone and said "Hello Bob"
Jack called Bob on his phone and said "Hello Bob"
~~~

#### Output

~~~
Alice -> Bob: Hello
Alice -> Bob: Hello
Alice -> Bob: Hello
~~~

Here the third print is incorrect. It should have been `Jack -> Bob: Hello`. We will fix this in the next section.
