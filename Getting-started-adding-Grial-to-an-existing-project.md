The best experience while working with Grial is to start a new project based on our sample provided with the purchased file.
This will be really smooth and fast for you to almost forget about the UI development.

In some other cases, people need to add Grial to an existing project, which could mean some extra work.

Here we will have a list of tips, workarounds, and FAQs related.

## FAQs
### Referencing artina dlls
**Question:** I'm presumably missing a reference in the iOS project. I've looked, but I can't spot what's missing.

**Answer:** It seems you maybe forgot to reference some dll from our. xam file?

Just in case, take a look below, once you extract the content form the .xam file you will see something like the following folder structure. You need to reference the dll files inside "lib" folder in order to have Grial working properly:


![image](https://cloud.githubusercontent.com/assets/15996999/11590259/b8c7750c-9a6d-11e5-9e62-6847adef0edc.png)
 
![image](https://cloud.githubusercontent.com/assets/15996999/11590268/c48c07b8-9a6d-11e5-8ac4-b13c22a65832.png)

![image](https://cloud.githubusercontent.com/assets/15996999/11590276/ce4af0ca-9a6d-11e5-843f-e1af4e38a4c0.png)