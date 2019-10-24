# Design concept
We are designed for households. Our design consists of three main components, a home terminal, a mobile touch panel and a smart socket. The main concern of our design is the touchable operation display controller.

The mobile display touch device mainly consists of a touchable display screen, which is divided into upper, middle and lower layers. The upper and lower layers are the display area of high energy consumption appliances, the display area of dormant appliances and the display area of normal operation appliances. The control panel will display all running, unrunning, and power-hungry devices. They will appear as ICONS. The icon has two options, one is emoji, the other is a thumbnail of the device it represents, and in the emoji state, the device name is displayed below the emoji. Users can switch between the two ICONS as they wish. The device will receive the processed data from the home terminal device and display it directly. If a high energy consumption device is detected, the icon will be displayed directly in the high energy consumption area, and the icon will produce some interactive effects, such as vibration. If it's an emoji, it's an unhappy emoji in a high-power area. If it is a thumbnail of a home appliance, it will appear in red. The device icon with no middle workspace will be grayed out. Under normal circumstances, the emoji or thumbnail image of a working appliance will be displayed in its own color. The device can not only observe the power consumption of household appliances, but also control the switch of household appliances. Simply drag the icon of the high-energy zone or the emoji of the running zone to the middle dormant zone to turn off the appliance. Similarly, you can drag the icon of the dormant state area to the bottom of the working area, and then turn on the power of the appliance.


# Paper prototype-Design

![](https://i.imgur.com/H3ruR6h.jpg)

We came up with the idea of our design, and we made this real paper prototype. The first version of our paper prototype was designed for the most important function of the control panel. First of all, we designed the main interface of the control panel, which, like the overall design, is divided into three layers: energy-consuming appliances, appliances in a dormant state and appliances in normal operation. For graphic representation, our emoji and thumbnails of appliances. There are three types of emojis, and the gray state represents the appliances in the dormant state. Emojis with original colors are divided into unhappy emojis and happy emojis, which respectively represent dry energy consumption appliances and normal operation appliances. The thumbnail of home appliance also divides into 3 kinds, red home appliance thumbnail shows the home appliance that consumes a lot of energy, gray home appliance thumbnail shows the home appliance that is in dormancy state, the home appliance thumbnail of primitive color shows the home appliance that runs normally. All the operations on the operation panel will get some feedback in the display area of the appliance simulation.


# Paper prototype-Test plan
1. Introduce all areas
2. Turn on the appliances in the dormant state
3. Observe the changes in the display area
4. Turn off all running appliances
5. Observe changes in the display area
6. Move an electrical appliance in an area of high energy consumption to an area of normal operation and then to a dormant area
7. Observe changes in the display area



# Paper prototype-Testing & Evaluating
This is the detailed data obtained through the questionnaire after the end of the test of the low-fidelity paper prototype.

![](https://i.imgur.com/gV2xluZ.png)

![](https://i.imgur.com/7Ehch1i.png)

![](https://i.imgur.com/iSnGj1M.png)

![](https://i.imgur.com/rgWxweK.png)

![](https://i.imgur.com/tvc7yYP.png)

![](https://i.imgur.com/eQnuTGo.jpg)

![](https://i.imgur.com/3KHvkKp.jpg)

![](https://i.imgur.com/vovSZgg.jpg)

![](https://i.imgur.com/Z2VkilF.jpg)

After testing and investigating the paper prototype, we got a lot of conclusions through summarization and analysis.
First of all, most of the interviewees accept this form of design, and they will be more likely to accept such a way of control. With the simplest design, we only have three operating areas left in the interface, which not only conveys the design concept that we have simplified, but also the data obtained through this research allows us to determine the overall design direction. 

At the beginning, because the description of the interview to the user was not very clear, we have always had doubts about the form we use emoji, because we are not sure that such a form can be widely recognized by users, and we are worried that users will Can not accept such a design concept. But our test results made us sure that the correct choice to use emoji is correct. Through the test of the data found that a large number of users can accept this design, and that this design is interesting. So we officially confirmed through this interview that emoji is the main way to visualize our energy consumption.

In order to meet a wider range of needs, we have taken an alternative, using the icon of the home appliance as an alternative to emoji, and we have also investigated this. The results of the survey show that the interviewees are still very able to accept this alternative.

The way we design interactions has always been an area we all focus on, and we have done research to understand the way users really like interaction. Through the results, more users still prefer a more comprehensive way of interaction, emoji can jump on the screen, the device should emit a tone, and vibration feedback. From this we have learned that the interactions that users really need are not only visual but also full of physical and auditory reminders.

In the last step, we hope to get more opinions from the user survey, and then we ask the users what features we want to add. After sorting out, we find that users still tend to add a summary interface, that is, The user is allowed to browse historical usage and summary information.