# several Main Functions

After several rounds of testing and interviews, the basic functions required by the model have been determined. In the operation area on the left side of the web page, in order to simulate the real operating experience, the model needs three sets of GIF animations to achieve the effect of web page jump. Need to use the html <map> function to locate the coordinates of the required home appliances, then add the corresponding button on each coordinate, and set the button to be transparent, so that the user can jump to the corresponding sub-page by clicking the corresponding picture. 

Gif center link shown below
https://imgur.com/VgzGWp0

Gif left link shown below
https://imgur.com/odYCCSW

Gif right link shown below
https://imgur.com/CksAGoD


1.In order to allow emoji to respond according to the user's operation, the jquery library needs to be introduced in javascript. The animate method in jquery can realize that emoji moves or changes under certain conditions.

![](https://i.imgur.com/0kQxGN4.png?1)

2. In order to allow emoji to respond according to the user's actions, and with the emoji's expression changing, you can use $('#div1 img').attr('src','img/smile.png') to complete

3. We also add a ranking page , the system can generate images based on the collected user's household energy loss and the average value of appartment's energy consumption of all users. we use bootstrap to generate chart shown below

![](https://i.imgur.com/1zZbXcf.png?1)

![](https://i.imgur.com/dqofZqB.png?1)


By ranking to let the family's energy consumption compare with the community or friends, users can understand themselves. Contribution to saving energy. By visualizing data, let them know how their behavior has changed for energy saving and give them a sense of honor.

