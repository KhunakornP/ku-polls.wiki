## Domain models for KU polls

### Iteration 1&2 domain model
![Iteration1 domain model](https://github.com/KhunakornP/ku-polls/blob/main/images/iteration1%20domain%20model.png)

Questions represent the poll questions on the site.\
Each Question can have many Choices but Choices may only have 1 Question associated with it.

### Iteration 3 domain model
![Iteration3 domain model](https://github.com/KhunakornP/ku-polls/blob/main/images/iteration3%20domain%20model.png)

Each User may only have one vote per question, and each Vote has a choice associated with it.
In order to count the votes for each choice the program uses this method:
```
from itertools import count


def votes(this_choice: Choice) -> int:
    return count(Vote.objects.filter(choice=this_choice))
```