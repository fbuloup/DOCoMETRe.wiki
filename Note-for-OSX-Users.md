If you get the error window below the first time you try to launch DOCoMETRe, it means there is a problem with the **_com.apple.quarantine_** attribute.

<img src="https://github.com/fbuloup/DOCoMETRe/blob/master/AppleQuarantine.png" width="500">

This attribute must be removed from the application. To do so, please follow these instructions :

* In terminal App., navigate to the folder where **Docometre.app** is installed. To check the attribute **_com.apple.quarantine_** has been applied to the application, simply type this command :
```code
xattr Docometre.app
```
You should have a return telling the attribute is part of the application :
```
com.apple.quarantine
```
* If so, to solve the problem and be able to launch DOCoMETRe, type this command in terminal window :
```code
sudo xattr -d com.apple.quarantine Docometre.app
```

You may also encounter an execution rights problem. Simply type this command after previous one in same terminal :
```code
sudo chmod 755 Docometre.app/Contents/MacOS/DOCoMETRe
```
