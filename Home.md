Welcome to the ESStorage wiki!
# Today I want to show you: How to Use ESStorage!
## lets Go
### watch this set code👀
`LocalStorage.setItem("Password" , "1234")`
<== this is **NOT Safe**

to make it safe, write down this code:

`es("password" , "1234" , "MSADEV")` 

set your password in last index to make it safe
## watch this get code👀:
`localStorage.getItem("password")` enyone can get `password` even **HACKERS**

So what should we do?
do this:
es("password" , undefined , "MSADEV")

**perfect!**

## now you want to see all of your stored ESStorages?
it's easy
1. write:`esShowAll("MasterKeyYouWant")`
master key can be anything you want
2. Run your project once, and the key will be stored permanently.

3. Delete your master key from the function call (for safety).

4. Later whenever you want to see all stored items, just use:`esShowAll("YourMasterKey")`
## now you can also delete items!

do this:
`esDelete("Your Key" , "Your Password")`

## do you want to delete all items?
do this:

`esDeleteAll("Master Key you stored for esShowAll")`

***
did you see how much is this easy?
Use And Enjoy

**MSA Development**