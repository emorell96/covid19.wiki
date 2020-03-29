Welcome to the covid19 wiki!
Here you can find information about this library which aims to have current data on at least 6 countries currently facing the Covid 19 pandemic. The library has multiple folders. In the data folder, you'll find the raw data I use. Each country is a separate text file with four columns. The first one is days, in the number of days of data that we have, this might be updated at one point to dates but this requires more working parsing than just a simple integer. The second column is the total cumulative cases in that country, the third column number of recovered people, and the fourth is the total of deaths.

The code folder has 2 python files in it. covid19.py and SIIR.py. The first one analyses the exponential growth of multiple countries using the raw data and introduces a VERY basic model called the SIR model. The second file, the most important one, contains the implementation of my own more complex deterministic model which you can find in my post on Math Stack Exchange here: https://math.stackexchange.com/questions/3591060/creating-a-siir-susceptible-infected-isolated-recovered-model-using-differe

The model has a lot of features the first basic one doesn't. You take into account deaths, isolated people after feeling sick, and you can even model a compulsory quarantine by setting the parameter isolation = True.

Now for most of the data, I wouldn't recommend using the compulsory quarantine feature since the quarantine enters the model already through the parameter c, and anyways for a better prediction is better to just let the model evolve without much introduction of outside and unknown parameters (because we cannot link the quarantine to current data, we can just know that the effects of the isolation will be shown in the data by slowing down the spread and making the c coefficient lower).

Now the parameters are gotten through a fit to the current data which aims at fitting the total cumulative cases, recovered people, and deaths at the same time with the same set of parameters. Once the fit is done, we extrapolate the data by letting the model evolve beyond the availability of data.

You can still use the compulsory quarantine feature to explore how effective very strict quarantines are and especially to realize how long they actually need to be.

Any question? Please don't hesitate to ask on Twitter at @emorell96.