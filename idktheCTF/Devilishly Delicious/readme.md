# [OSINT] Devilishly Delicious — H3ap
**Author - idk{velta}**

## Challenge
The description provides that we need to find a particular old animation and at its 0:59 time frame there is a board which shouldn't be used for a pie and is reviewed as 10/9 by someone on the Internet. 

## CLues and Hint
Key clues in the challenge description are ```days of old?```,```memory from a kitchen```,```animation```,```Meow!```,```at 0:59```, ```board for pie```,```review```,```10/9 will buy again!! ``` 

During the competition we are also provided with a hint by the organiser so we narrow down our options to social media blog platforms like Medium, Tumblr,etc.

![hint](https://github.com/r1sh1-techy/CTF-Writeups/blob/52947c770c09bce63292b0298d471fde6a2a9c53/idktheCTF/hint.jpg)

## Solution
### Finding the Animation and Item
I started by googling the clues from the challenge itself ,if we search **days of old merchant pie animation**, we get [this](https://youtu.be/vO4gi8LeKck?si=4q0Razpomz4nZczy) in the search results ,and its lyrics matches with the challenge description ```There lived a merchant in the days of old,```.


![devil](https://github.com/r1sh1-techy/CTF-Writeups/blob/0f1aaa398d53248a615c3d00c80ccd5e1f75cff3/idktheCTF/devil.jpg)      


However, we dont get any leads at 0:59 time frame of the video . Under this video we are recommended a fan made animation by [DavidTheMeow](https://www.youtube.com/@DavidTheMeow) which matches the clue ```Meow!```. Upon watching the video, at 0:59 we get to see a **Ooni Bamboo Pizza Peel & Serving Board** which confirms us the item.

![meow](https://github.com/r1sh1-techy/CTF-Writeups/blob/0f1aaa398d53248a615c3d00c80ccd5e1f75cff3/idktheCTF/meow.png)          ![item](https://github.com/r1sh1-techy/CTF-Writeups/blob/0f1aaa398d53248a615c3d00c80ccd5e1f75cff3/idktheCTF/item.png)  





### Finding the Review
After going through multiple blogs about Ooni boards on Medium,Tumblr and Blogger. I decide to try my luck with Facebook,I search **10/9 will buy again** and the [first post](https://www.facebook.com/share/p/1Cat5musez/) by Michael Smith contains the same frame from the music video . We go to his profile and confirm that his date of birth is 6th March ,2008. The challenge is done .

![review](https://github.com/r1sh1-techy/CTF-Writeups/blob/0f1aaa398d53248a615c3d00c80ccd5e1f75cff3/idktheCTF/review.jpg)

![flag](https://github.com/r1sh1-techy/CTF-Writeups/blob/0f1aaa398d53248a615c3d00c80ccd5e1f75cff3/idktheCTF/flag.jpg)

## Flag
`idktheCTF{march_6}`
