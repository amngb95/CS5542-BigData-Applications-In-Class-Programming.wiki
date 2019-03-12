# Team 3 : SINEW

# Team Members : 

### Anvesh Mandadi - 17
### Hiresh Jakkala Bhaskar - 8

# Objective
To Generate the Captions for Project dataset(Indoor Activities) using the Show and tell Model and we need to generate 4 captions for each image and report the accuracy of the Image in BLEU, CIDER, METEOR and ROGUE measures

# Code Implementation
Python code for Generating the captions is below :
In the Images path I have given my dataset Images and pass that all images as *.jpg to tf.flags.DEFINE_STRING for Input_files.

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Inference.PNG)

Input Images for Generating the captions are below :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/InputImages.PNG)

4 captions needs to be generated for each image by setting the beam Size=4 and the code is below :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Caption_Generator.PNG)

# Output :
Output of the Captioned images:
In Images path there are 248 Images and captions are generated for all those images which are shown below :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Captions1.PNG)

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Captions2.PNG)

# Accuracy
Code for Blue Accuracy :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Blue.PNG)

Code for Cider Accuracy :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Cider.PNG)

Code for Meteor Accuracy :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Meteor.PNG)

Code for Rouge Accuracy :

![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Rouge.PNG)

Accuracy of captions are calculated based on the Image captions what we got from show and tell Generator and the captions generated from Flickr8k  of my dataset
![](https://github.com/amngb95/CS5542-BigData-Applications-In-Class-Programming/blob/master/LabAssignments/Lab2/Documents/Accuracy_Output.jpeg)

# Conclusion :
Finally Captions are Generated are all Images and Accuracy also calculated for the Images captions in Bleu,Metor,Rouge,cider










