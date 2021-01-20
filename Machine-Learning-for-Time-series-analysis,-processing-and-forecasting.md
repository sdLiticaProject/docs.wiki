# Overview

This page contains research results about various applications of Machine Learning (ML) in area of time series data processing and analysis

# Most common areas and problems for applications

Nowadays many applications (e.g. image classification, speech recognition, stock market and weather forecasting) capture data over time constituting time series. Machine learning approach can be used in all such areas and time series analysis has found extensive usage in our daily life. 

**Finance**

Time series analysis using machine learning has been widely used in financial applications. In fact, most of the financial applications in recent times use some form of machine learning to predict and forecast.
Machine learning approach does not require any apriori knowledge about data. That is why it is suitable for modelling complex, chaotic and noisy financial data which is free from statistical assumptions about it.

**Sports**

Sports produce tons of various data which can provide an insight into upcoming events. Machine learning has different applications in sports and its aim is to answer questions that can assist in competitive planning, strategy designing and even predicting an outcome of games, player’s longevity and their career graph. Sports analytics is an independent wide field of research where machine learning takes a great part.

**Bioinformatics**

Machine learning is widely used in bioinformatics and health care. There are lots of various forms of data generated in this area, this data can be utilized for a better understanding of human anatomy and nature in general.

For example, there was research on molecular mechanisms of dental anomalies where machine learning was applied to analyze time series data. What is more, in recent research time series analysis was used to work with genomes. Apart from that, machine learning time series analysis was used for COVID-19 pandemic prediction.

**Natural disaster forecast**

Machine learning has been applied to disaster management by utilizing social media. As the number of Internet connections grows through mobile technologies, web applications, social media it provides an opportunity to gather, process and analyze real-time georeferenced data. 

**Anomaly detection**

Detection of irregularity can be performed in almost any area that provides time series data, so anomaly detection is an application which has found its extensive usage in many fields of daily life. Sectors like cybernetics, banking and finance, aviation, health care, bioinformatics and others widely use solutions for automated spam detection, credit card frauds based on the usage pattern.

**Correlation search**

Algorithms for efficient correlation search in time series data can be implemented using machine learning. For example, time series can be embedded into a low-dimensional Euclidean space with the use of Fourier transform and neural network. The given space is learned such that time series correlation can be effectively approximated from Euclidean distance between corresponding embedded vectors.

# Approaches and solutions

First of all, a distinction between _time series analysis_ and _time series forecasting_ should be made. _Time series analysis_ comprises methods for analyzing time series data in order to extract meaningful statistics and other characteristics of the data. Whereas, _time series forecasting_ is the use of a model to predict future values based on previously observed values.

### Time Representation for Processing

By definition, a _time series_ is a series of data points that are listed in time order. A time series can be regarded as a sequence of discrete-time data and covers a continuous time interval. Correct ordering within a time series is very important because there is a dependency on time.

When we deal with data that has a temporal extent, one way to represent time is to explicitly associate the serial order with one dimensionality of the data. Time series data differs from cross-sectional data in the way that there exist a natural temporal ordering of the observations. It is also distinct from spatial data where the observations typically relate to geographical locations.

In data processing, the serial nature of temporal data is at odds with the parallel nature of digital computation. Therefore, a common approach of processing temporal data is the attempt to "parallelize time" by giving it a _spatial representation_ - the temporal data is sequentially segmented into vectors with a fixed length where time is explicitly represented as one dimension. This approach, however, requires some interface with the world, which buffers the input, so that it can be presented all at once. Furthermore, this approach does not easily distinguish a relative temporal position from an absolute temporal position. The spatial representation of time treats time as an explicit part of the input.

The relative temporal structure can be reserved in the face of absolute temporal displacements if time is represented implicitly by its effects on processing rather than explicitly as in a spatial representation. For this purpose, the processing system should contain dynamic properties that are responsive to temporal sequences. One approach to implement these properties is to employ recurrent links in order to provide _networks with dynamic memory_.

Machine learning models/approaches that can be used for time series analysis/forecasting:
* [Random forest](https://en.wikipedia.org/wiki/Random_forest)
* [Gradient boosting](https://en.wikipedia.org/wiki/Gradient_boosting)


* [Time delay neural networks (TDNN)](https://en.wikipedia.org/wiki/Time_delay_neural_network)
* [Feedforward neural network (FNN)](https://en.wikipedia.org/wiki/Feedforward_neural_network)
* [Recurrent neural network (RNN)](https://en.wikipedia.org/wiki/Recurrent_neural_network)
    * [Long short-term memory (LSTM)](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [Temporal convolutional network (TCN)](https://dida.do/blog/temporal-convolutional-networks-for-sequence-modeling)
* [Beat tracking algorithm](https://dida.do/blog/beat-tracking-with-deep-neural-networks)
* [Autoregressive integrated moving average (ARIMA)](https://ru.wikipedia.org/wiki/ARIMA)


### RNN

Recurrent neural networks are networks with loops in them for previously gathered information to persist. Traditional neural networks throw everything away and start thinking from scratch again on every step. They don't have persistence.

<p align="center">
 <img src="https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/RNN-rolled.png" width="10%">
</p>

A recurrent neural network can be thought of as multiple copies of the same network, each passing a message to a successor. This chain-like nature reveals that recurrent neural networks are intimately related to sequences and lists. They’re the natural architecture of neural network to use for such data.

<p align="center">
 <img src="https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/RNN-unrolled.png" width="50%">
</p>

**RNN disadvantage**

RNNs work great in situations where the gap between the relevant information and the place that it’s needed is small. For example, consider a language model trying to predict the next word based on the previous ones. If we are trying to predict the last word in “the clouds are in the sky,” we don’t need any further context – it’s pretty obvious the next word is going to be sky.

However, recurrent neural networks struggle with long term dependencies: as that gap grows, RNNs become unable to learn to connect the information. Consider trying to predict the last word in the text “I grew up in France ... [lots of text] ... I speak fluent French.” Recent information suggests that the next word is probably the name of a language, but if we want to narrow down which language, we need the context of France, from further back. The gap between the relevant information and the point where it is needed can become extremely large.

<p align="center">
 <img src="https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/RNN-longtermdependencies.png" width="50%">
</p>

In theory, RNNs are absolutely capable of handling such “long-term dependencies.” A human could carefully pick parameters for them to solve toy problems of this form. Sadly, in practice, RNNs don’t seem to be able to learn them.

### LSTM Networks

Long Short Term Memory networks are a special kind of RNN, capable of learning long-term dependencies.

LSTMs has the chain like structure as well as standard RNNs. However, the repeating module has a different structure. Instead of having a single neural network layer, there are four, interacting in a very special way.

<p align="center">
 <img src="https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/LSTM3-chain.png" width="60%">
</p>
<p align="center">
 <img src="https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/LSTM2-notation.png" width="40%">
</p>

**Core idea of LSTMs**

The key to LSTMs is the cell state, the horizontal line running through the top of the diagram.

The cell state is kind of like a conveyor belt. It runs straight down the entire chain, with only some minor linear interactions.
The LSTM does have the ability to remove or add information to the cell state, carefully regulated by structures called gates.
Gates are a way to optionally let information through. They are composed out of a sigmoid neural net layer and a pointwise multiplication operation.

The sigmoid layer outputs numbers between zero and one, describing how much of each component should be let through. A value of zero means “let nothing through,” while a value of one means “let everything through!”

An LSTM has three of these gates, to protect and control the cell state.
<p align="center">
 <img src="https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/LSTM3-C-line.png" width="60%">
</p>


# Related publications

**Application examples**

1. [Machine learning and time series: Real world applications](https://www.researchgate.net/publication/322002339_Machine_learning_and_time_series_Real_world_applications)

    This paper reviews real-life applications of Machine Learning approach for Time Series concept. It describes researches that took place over the last, years and groups them by application area in daily life.

2. [Financial Time Series Forecasting with Deep Learning: A Systematic Literature Review: 2005-2019](https://www.researchgate.net/publication/337671146_Financial_Time_Series_Forecasting_with_Deep_Learning_A_Systematic_Literature_Review_2005-2019)

    This paper provides a literature review on Deep Learning studies for financial time series forecasting implementations. The studies are categorized according to their intended forecasting implementation areas (e.g. index, forex, commodity forecasting) and grouped based on their Deep Learning model choices (e.g. Convolutional Neural Networks (CNNs), Deep Belief Networks (DBNs), Long-Short Term Memory (LSTM)). Apart from that, this paper highlights the possible opportunities for future research in the financial area.

3. [Learning Correlation Space for Time Series](https://arxiv.org/pdf/1802.03628.pdf)

    A general approximation framework is proposed in this paper. It can be used for a variety of correlation search queries in time series datasets. Fourier transform and neural network are used to embed time series into low-dimensional Euclidean space, and construct
nearest neighbour search structures in the embedding space for time series indexing to speed up queries. This method’s accuracy can be guaranteed under certain regularity conditions. Apart from that, there are some directions for further work suggested in this paper and several interesting observations found during the research described.

4. [Drout forecasting based on machine learning of remote sensing and long-range forecast data](https://www.researchgate.net/publication/307529324_DROUGHT_FORECASTING_BASED_ON_MACHINE_LEARNING_OF_REMOTE_SENSING_AND_LONG-RANGE_FORECAST_DATA)

     This paper presents drought forecasting models to provide high-resolution drought information based on drought indicators for ungauged areas. The developed models predict drought indices of the 6-month Standardized Precipitation Index (SPI6) and the 6-month Standardized Precipitation Evapotranspiration Index (SPEI6). In the research, an interpolation method based on multiquadric spline was tested as well as three Machine Learning models: Decision Tree, Random Forest and Extremely Randomized Trees. The methods were tested to enhance the provision of drought initial conditions based on remote sensing data. Machine Learning-based methods performed better than interpolation methods for both classification and regression, and the methods using climatology data outperformed the methods using long-range forecast. The model based on climatological data and the Machine Learning method outperformed overall. 


5. [Application of machine learning time series analysis for prediction COVID-19 pandemic](https://link.springer.com/article/10.1007/s42600-020-00105-4)

    This study uses Machine Learning models to decompose and predict the worldwide adjustment of COVID-19 mortality. The research is provided with 5 months of data (January 2020–May 2020) and using this data tries to forecast the number of deaths for the future using Autoregressive Moving-Average model (ARMA), Autoregressive Integrated Moving Average model (ARIMA), Holt's linear trends and Wavelet-Based Forecasting model. Contains no information about the methods, only the results - just an example of an application.

6. [Using machine learning to draw inferences from pass location data in soccer](https://onlinelibrary.wiley.com/doi/abs/10.1002/sam.11318)

    This paper presents two approaches to analyzing pass event data in soccer.  In this study, the teams are characterized by where on the pitch they attempt passes, and can be identified by their passing styles. The paper uses pass locations to classify teams and predict shots. Apart from that, there are the weights of the predictive model used to rank players by the value of their passes.

7. [Embarrassingly Parallel Time Series Analysis for Large Scale Weak Memory Systems](https://arxiv.org/pdf/1511.06493.pdf)
    * Theoretical background on time series analysis, estimators, motivation
    * A general programming paradigm for weak memory estimation

    Shown how weak memory models in time series analysis can be estimated and used in the context of big distributed data sets. Identifying how many lagged values are necessary to the calibration of the model the user wants to implement is a necessary preliminary step. It paves the way to building up a distributed set of overlapping partitions.

8. [Time series analysis with apache spark and its applications to energy informatics](https://energyinformatics.springeropen.com/articles/10.1186/s42162-018-0043-1)

    Shows the approach to Apache spark and its work with time series.


**Approaches and solutions**

0. [Machine Learning Strategies for Time Series Forecasting](https://www.researchgate.net/publication/236941795_Machine_Learning_Strategies_for_Time_Series_Forecasting)
1. [Machine Learning Approaches for Time Series. Part 1. LSTM](https://dida.do/blog/machine-learning-approaches-for-time-series#:~:text=In%20machine%20learning%2C%20there%20are,the%20data%20is%20represented%20at)
2. [Machine Learning Approaches for Time Series. Part 2. TCN](https://dida.do/blog/temporal-convolutional-networks-for-sequence-modeling)
3. [Machine Learning Approaches for Time Series. Part 3. Beat tracking algorithm](https://dida.do/blog/beat-tracking-with-deep-neural-networks)
4. [A Wavelet-Based Method for Time Series Forecasting](https://www.researchgate.net/publication/261023245_A_Wavelet-Based_Method_for_Time_Series_Forecasting)
5. [Uncertain Prediction for Slope Displacement Time-Series Using Gaussian Process Machine Learning](https://www.researchgate.net/publication/330768376_Uncertain_Prediction_for_Slope_Displacement_Time-Series_Using_Gaussian_Process_Machine_Learning)
6. [Time-Series Forecasting](https://www.researchgate.net/publication/228145036_Time-Series_Forecasting)
    Overview of non-ML approaches. This technical note introduces approaches to forecasting in general, simple moving averages and exponential smoothing, accounting for seasonality in forecasting, accounting for trend in forecasting, and implementing a forecasting model. Holt and Winter models for exponential smoothing are included.

7. [Deep Neural Network Ensembles for Time Series Classification](https://arxiv.org/abs/1903.06602v2)
8. [Recurrent Neural Networks for Multivariate Time Series with Missing Values](https://arxiv.org/abs/1606.01865v2)
9. [Deep Learning For Time Series Classification](https://arxiv.org/pdf/2010.00567v1.pdf)
    It's something big and smart. Need to check it out thoroughly.
10. [Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)

**Forecasting problem**
1. [Unsupervised Pre-training of a Deep LSTM-based Stacked Autoencoder for Multivariate Time Series Forecasting Problems](https://www.researchgate.net/publication/337930543_Unsupervised_Pre-training_of_a_Deep_LSTM-based_Stacked_Autoencoder_for_Multivariate_Time_Series_Forecasting_Problems)
2. [The Multi-Rule & Real-Time Training Neural Network Model for Time Series Forecasting Problem](https://www.researchgate.net/publication/251826524_The_Multi-Rule_Real-Time_Training_Neural_Network_Model_for_Time_Series_Forecasting_Problem)
3. [Data Envelopment Analysis for Selection of the Fitness Function in Evolutionary Algorithms Applied to Time Series Forecasting Problem](https://www.researchgate.net/publication/271419869_Data_Envelopment_Analysis_for_Selection_of_the_Fitness_Function_in_Evolutionary_Algorithms_Applied_to_Time_Series_Forecasting_Problem)
4. [Taxonomy of Time Series Forecasting Problems](https://machinelearningmastery.com/taxonomy-of-time-series-forecasting-problems/#:~:text=A%20time%20series%20forecasting%20problem%20in%20which%20you%20want%20to,regression%20type%20predictive%20modeling%20problem.&text=%E2%80%9D%7D%20are%20categories.-,A%20time%20series%20forecasting%20problem%20in%20which%20you%20want%20to,classification%20type%20predictive%20modeling%20problem.)

***

If you are enough lazy to read all this info you can just watch the video :)
* [Introduction to Forecasting in Machine Learning and Deep Learning](https://youtu.be/bn8rVBuIcFg)
* [Two Effective Algorithms for Time Series Forecasting](https://youtu.be/VYpAodcdFfA)