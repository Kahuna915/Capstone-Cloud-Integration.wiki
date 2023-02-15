Username: Administrator

Password: Password1234!

Setting up AD guide:
https://github.com/Kahuna915/Tech-Journal/wiki/Server-2019%2C-ADDS-and-DNS
Test users:

![image](https://user-images.githubusercontent.com/62860262/218334965-fda2f16a-4912-41c0-b6b6-8947362f36e6.png)

Groups made:

![image](https://user-images.githubusercontent.com/62860262/218334972-ee6d2cc3-a52a-44b7-abf4-7be681d1d4db.png)


Supernatural is domain admins:

![image](https://user-images.githubusercontent.com/62860262/218334979-105ce22c-d4d5-4e72-82e0-86a9eeff5210.png)


& Secret Agent is various jobs:

![image](https://user-images.githubusercontent.com/62860262/218334984-8d41e161-54b9-4a46-8abf-bac9b258c430.png)


IP info
After much testing I realized my PC is ipv6 and so is AD.
I went into network settings and disabled ipv6:

![image](https://user-images.githubusercontent.com/62860262/218334994-f9ce55a9-e63e-47c7-b11a-7c5c0704f2da.png)


Then I ran this command to find public IP:

![image](https://user-images.githubusercontent.com/62860262/218334996-b25f9186-edb0-4db9-b716-9faf06868871.png)


Then I pinged and nslookuped from my host machine:

![image](https://user-images.githubusercontent.com/62860262/218335002-f6f80b31-ec05-488a-bd52-be27c9efbb0e.png)


And I then to make sure it is the correct IP I ran the nslookup on my AD:

![image](https://user-images.githubusercontent.com/62860262/218335006-d5f5f7aa-59cd-43e8-8e37-5e66f9f17190.png)


Which then tells me that it is the localhost.


Now joining the AWS server:
I created this user and group that should fill these prerequisites:
Read users and groups - Required
Join computers to the domain - Required only when using Seamless Domain Join and WorkSpaces
Create computer objects - Required only when using Seamless Domain Join and WorkSpaces

![image](https://user-images.githubusercontent.com/62860262/218335025-517c4771-1b95-4989-b658-81b628c5ae51.png)


This is what I tried:

![image](https://user-images.githubusercontent.com/62860262/218335030-308b3aa8-cc5b-42cc-879c-51e4f520d58c.png)


It sadly failed because the vpc is probably having a hard time finding the address.

