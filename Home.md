Welcome to the NullTerminator wiki!

The following is a example of applying the tool on a null check from the FindBugs project:

1. The initial null check:
![](https://cloud.githubusercontent.com/assets/12694811/16297210/925a503c-3938-11e6-962e-85b5982e74a7.png)

2. We performed the refactoring and the null check was replaced with a polymorphic call:
![](https://cloud.githubusercontent.com/assets/12694811/16297211/925befc8-3938-11e6-9b8a-66f35ad02eab.png)

3. The code from the null check was extracted in 2 new methods who were moved in the class representing the type of the variable and the class replacing the case when the variable was null:
![](https://cloud.githubusercontent.com/assets/12694811/16297209/925a1810-3938-11e6-8299-5e0a992effc4.png)
![](https://cloud.githubusercontent.com/assets/12694811/16297212/925db5b0-3938-11e6-9f24-088acab41105.png)

4. We ran the null finding algorithm and found two possible places where null should be replaced with an instance of the null class. We manually instantiate the variable in the first case:
![](https://cloud.githubusercontent.com/assets/12694811/16297208/925a0dde-3938-11e6-8abf-6465beb4ccb5.png)
![](https://cloud.githubusercontent.com/assets/12694811/16297207/92288066-3938-11e6-819b-545580898dd4.png)

5. In the second case however, we observe that instantiating the field 'last' would be pointless since we are covered by the 'if' from the method 'isLastWild'.
![](https://cloud.githubusercontent.com/assets/12694811/16297213/925f326e-3938-11e6-8627-dc84b9fb7a54.png)