Welcome to the NullTerminator wiki!

The following is a example of applying the tool on a null check from the FindBugs project:

1. The initial null check
![](https://cloud.githubusercontent.com/assets/12694811/16260852/ca0e3e20-3871-11e6-97d1-f9c0e1de2286.png)

2. The replacement of the null check with the polymorphic call
![](https://cloud.githubusercontent.com/assets/12694811/16260851/ca0dd9d0-3871-11e6-931d-b02013961dcf.png)

3. The classes containing the methods created following the refactor process
![](https://cloud.githubusercontent.com/assets/12694811/16260849/c9de3f68-3871-11e6-8888-f98efe61ac9d.png)
![](https://cloud.githubusercontent.com/assets/12694811/16260847/c9dc70fc-3871-11e6-814d-bf3c0fadb685.png)

4. We found 2 places where null should be replaced
![](https://cloud.githubusercontent.com/assets/12694811/16260850/c9df1e74-3871-11e6-9923-72d387a2770f.png)
![](https://cloud.githubusercontent.com/assets/12694811/16260846/c9d92064-3871-11e6-9de2-e3f2687cb0db.png)

5. Finally, we manually replace the null values with an instance of the new null object
![](https://cloud.githubusercontent.com/assets/12694811/16260848/c9dcf798-3871-11e6-908a-79b8d4fd7fad.png)
![](https://cloud.githubusercontent.com/assets/12694811/16260845/c9d85c56-3871-11e6-91d1-8406ffadad56.png)