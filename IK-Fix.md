# NOTE: This is VR only feature
IK Fix is basically local fix for fullbody tracking. It attaches your headset viewpoint exactly to where you set viewpoint in unity and forces head to stay with your headset. Now, there are few caveats to this “solution”, your head and hip should match avatar’s head and hip to minimalize stretching/clamping. At the moment if your tracking is somewhat set correctly you should see little stretching of spine and chest when laying down. Biggest advantage is that (at least locally) your head is matching reality so you don’t see inside of your avatar in humanoid avatars. Depending on whether you prefer your hands representing reality or touching headset equal to touching face in game you may need to have viewpoint inside head. I found best results when viewpoint is set between avatar eyes:

![Side View](https://i.imgur.com/zG7iuTE.png)

Front View:

![Front View](https://i.imgur.com/bwr5Lje.png)

**NOTE:** This feature causes desync with other players.

**NOTE:** This feature is not magic solution for IK problems/badly made avatars.