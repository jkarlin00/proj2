DSCI 311 Project 2
Jacob Karlin
readme written 12/22/26

Welcome to my project! this is the first time that I've worked on a project primarily with AI to write code. We were instructed  to pick our own data, and then explore it, and develop questions to inference and predict.

    For my data, because of my love for baseball I chose to work with two datasets by the same author: 
    https://www.kaggle.com/datasets/brendanmcguinness/every-mlb-pitch-2025
    https://www.kaggle.com/datasets/brendanmcguinness/every-mlb-pitch-2026

    all credits for data go to Brendan McGuinness for compiling the data.
    I primarily wanted to know why the rays threw so many changeups, and then what characteristics of changeups had the most impact. suprisingly, velocity and spinrate alone had minimal impact on whether a pitch would be a strike. the primary indicator was location.

    when doing my predictions on balls and strikes, I trained my model on my 2025 data, and then my test set was my 2026 data, so about half my data was training and half was test. despite this, I was able to get a model that slightly under predicted strikes, but had an AUC of 0.91, so it was fairly good at predicting balls and strikes accurately.
    since this model was dominated by location data, it was useful at predicting whether a pitch would be a strike based on location, but limited in the sense that we haven't modeled how to get to those specific locations, or even how hitters react to pitches.