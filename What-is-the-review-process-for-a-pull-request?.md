## Motivation
Code reviews (CR) are a more formal and focused way of saying _Hey, what are your thouhghts about this changes I'm proposing?_. We generally look for someone else's opinion on something we've done as we'd like to   

* validate that our thinking is correct or identify things we missed
* check whether the code we've written is understandable - it's easy to assume it all makes sense as you wrote it, but that's not always true
* make sure we adhere to the codebase style
* learn if there are better ways to do something
* help others understand more about a part of the code - this may be more subtle but having someone perform a CR may have benefits for them as well
as they can learn a new method of doing something or explore a new part of the codebase.
* CRs improve our ability to read, navigate and communicate about code

Regardless of the level of experience everyone's code should be reviewd. And, regardless of the level of experience, everyone is able to review a code change. (If not sure about a code fragment, it's better to ask - you might learn somtehing or even find a hidden bug)

## What should I look for when reviewing code
While you can just look at the code online, you should also check out the source branch and try running the code and see if you can spot any problems / edge cases.  

When you're reviewing someone else's code
* __Scope__: take some time to understand things on the high level how are the changes contributing to the outcome mentioned in the PR title and description? Are the changes affecting any unrelated parts of the code?
* __Desing__: is the code well-designed and approriate for your system?
* __Functionality__: Does the code behave as the author likely intended? Is the way the code behaves good for its users? PRs will be related to tickets on your board - do the changes fully address the task in the ticket?
* __Naming__: Are variable / function names and paramenters clear?
* __Readability__: Does the code make sense to you? Were there enough comments and were all of them useful?
* __Style__: Does the code match the style of the rest of the codebase?


### Leaving a comment
You looked at the PR and think there are some parts that should be changed. You should use the web interface to leave a comment on the specific code line that you are refering to. Describe the issue, explain why you think is an issue and suggest some improvement ideas.

If some code fragment isn't very clear - leave a comment asking for more clarifications.

The author of the PR will be able to reply and start a discsussion thread on the PR itself. 

Sometimes people can't reach an agreement, so in those cases another pair of eyes is very helpful - ask another memeber to have a look at the specific thread.


There are a ton of articles online about code reviews, but it's one of those things where reading about it will only help you up to a point - you have to go ahead and do it. For further info you could have a look through google's engineering practices [Code Review Guide](https://google.github.io/eng-practices/review/).