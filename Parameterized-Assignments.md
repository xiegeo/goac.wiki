# Parameterized Assignments 

Parameterized assignments is only being brainstormed for now.

![A -> B (p)](http://g.gravizo.com/g?digraph G {
	node [shape=box];
    A -> B [label="p"];
	{ rank=same; A B }
  }
)

"A -> B (p)"  means "A have control over p in B" or "permissions of A is a super-set of the intersection between B and p". In parameterized assignments only the stated rules gets passed, this also means that B can have permissions that A does not have, and any deny rules over A does not also cover B.

Only the following parameterization is currently planned for implementation:

	{
		"name": "Alice",
		"assignments": [...],
		"levels": [{
			"elevate": "Carol",
			"over": "g",
			"level": {
				"appName": 2
			}
			"comments":{
				"note":"grant service called appName on server g with level 2 access to Carol"
			}
		}]
	}
	
This style of parameterization is intended to work with access defined by levels (higher is more access) or feature sets (1 is allow, one name per feature).

### Alternatives and work arounds

- Explicitly create specific vertices for each level of each endpoint, and use full assignments.
- Separate different levels and services to separate vertices and check them independently. This loses some granularity for a simpler graph, and a good choice if the organization already describe access control this way.