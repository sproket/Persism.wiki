# Sometimes Breaking Your Interface is the Right Thing To Do

Recently while working on Persism to move towards supporting Records I came across an issue.

Looking at my code in `MetaData` which probes POJOs to discover properties to match up with database columns, I realized that looking for methods with "get" "is" or "set" was not going to work. The reason is that Records don't conform to the older JavaBean specification - but for good reasons. Records are read-only so the methods don't use "get", they simply use methods named the same as the fields. This is actually hidden when using the "record" keyword in code

.... TODO FINISH