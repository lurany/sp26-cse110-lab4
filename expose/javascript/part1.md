1. values added: 20
2. final result: 20
3. You shouldn't use var because it uses function scope, where it makes variables accessible in places that are not supposed to be accessible.
4. values added: 20
5. Returns error due to result being declared with let inside the if block.
6. Returns error since result is declared with const, but got reassigned again. 
7. Returns error due to the previous question where result got reassigned, this means that it wouldn't even go past line 7.