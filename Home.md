Welcome to the LAB7_ wiki!

a. Description about the ICP

- Text preprocessing. Removing any unneeded data and applying various methods such as tokenization, pos, stemming, lemmatization, trigram, and named entity recognition. Also, using different classification models. 

b. Objective 

- The goal of the first objective is to change the classifier in the given code and change it to SVM. After the change compare the accuracy. Then applying additional changes such as ngram_range = (1,2) and stop_words ='english'. After applying the changes the accuracy of the models are compared. The goal of the second question is to use BeautifulSoup to extract text from wiki and apply tokenization, pos, stemming, lemmatization, trigram and named entity recognition. 

c. Design/ implementation(include screenshots with explanations)
1. The required libraries are first loaded. Then the dataset read and is trained and modeled using MultinomialNB and accuracy calculated. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/1.PNG)

2.For this the only thing changed is the model that is used. As per question 1 the svm model is applied and the accuracy compared.
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/2.PNG) 

3. The ngram_range is changed for the TfidfVectorizer and the model fitted with the new training dataset to see if it would change the accuracy. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/3.PNG)

4. The stop_word is changed and the svm model used to compare the accuracy. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/4.PNG)

5. The following pictures are from question 2. Importing the required libraries/packages. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/5.PNG)

6. Using BeautifulSoup to get the text and writing into a file named input.txt and then reading that file. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/6.PNG)

7. Applying sentence tokenization method.
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/7.PNG)

8. Applying word tokenization method.
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/8.PNG)

9. Looking at the frequency of the words to get better picture what needs to be removed. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/9.PNG)

10. Cleaning the data and looking at the frequency of the words. 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/10.PNG)

11. POS tagging 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/11.PNG)

12. Applying snowball stemmer 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/12.PNG)

13. Applying lemmatization 
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/13.PNG)

14. Applying NER
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/14.PNG)

15. Creating Trigrams from the words
![](https://github.com/irfancheemaa/LAB7_/blob/main/screenshots/15.PNG)
d. Video link 
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=72af042b-e499-420f-83a0-ace2014c9aea
e. Conclusion 

---i. What you have learned from the ICP
------ From the first question we can confirm that changing few parameters can improve the accuracy of the model depending of which model is used. For the second question learning how to efficiently clean data and apply tokenization, pos, stemming, lemmatization, NER and Trigrams and how it changes the dataset.  

---ii.What the challenge you have faced
-----The most difficult part was how to effectively clean the data. 