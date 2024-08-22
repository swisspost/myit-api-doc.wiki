### Q: I'd like to integrate my incident management system! What do I do?
A: Simply <a href="mailto:myit@post.ch">talk to us</a> - we'll help!

### Q: How do I authenticate?
A: We offer OAuth authentication. We will help you with that process.\
For your DEV environment we also offer basic Auth so you can get started quickly.

### Q: I looked at your [documentation](https://swisspost.github.io/myit-api-doc/incidentRestAPI.html) and we don't have a field called 'description'. Where I'm from, we call it 'title'.
A: Not to worry. Different strokes for different incident management systems. We offer mapping functionality that will translate fieldnames and values back and forth between your system and MyIT. That should save you some time and headaches.

Just provide us with a mapping table à la\
_$fieldNameWeDontKnow = $fieldNameWeKnow | $AllPossibleValues_\
and we'll take it from there.

### Q: What do you need from me?
A: We need a way to talk to you when one of our agents assigns an incident to you or if there are changes on an incident you sent us. We do this by sending you a request (see the concerned [sections in the documentation](https://swisspost.github.io/myit-api-doc/incidentRestAPI.html#/paths/~1callback/post)) with the info you need. To do that, we need an endpoint from you as well as a way to authenticate.
