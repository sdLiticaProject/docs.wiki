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

Machine learning models/approaches that can be used for time series analysis/forecasting:
* [Random forest](https://en.wikipedia.org/wiki/Random_forest)
* [Gradient boosting](https://en.wikipedia.org/wiki/Gradient_boosting)


* [Time delay neural networks (TDNN)](https://en.wikipedia.org/wiki/Time_delay_neural_network)
* [Recurrent neural network (RNN)](https://en.wikipedia.org/wiki/Recurrent_neural_network)
    * [Long short-term memory (LSTM)](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [Temporal convolutional network (TCN)](https://dida.do/blog/temporal-convolutional-networks-for-sequence-modeling)
* [Beat tracking algorithm](https://dida.do/blog/beat-tracking-with-deep-neural-networks)
* [Autoregressive integrated moving average (ARIMA)](https://ru.wikipedia.org/wiki/ARIMA)


# Related publications

Application examples:

1. [Machine learning and time series: Real world applications](https://www.researchgate.net/publication/322002339_Machine_learning_and_time_series_Real_world_applications)
2. [Financial Time Series Forecasting with Deep Learning: A Systematic Literature Review: 2005-2019](https://www.researchgate.net/publication/337671146_Financial_Time_Series_Forecasting_with_Deep_Learning_A_Systematic_Literature_Review_2005-2019)

This paper provides a literature review on Deep Learning studies for financial time series forecasting implementations. The studies are categorized according to their intended forecasting implementation areas (e.g. index, forex, commodity forecasting) and grouped based on their Deep Learning model choices (e.g. Convolutional Neural Networks (CNNs), Deep Belief Networks (DBNs), Long-Short Term Memory (LSTM)). Apart from that, this paper highlights the possible opportunities for future research in the financial area.

3. [Application of machine learning time series analysis for prediction COVID-19 pandemic](https://link.springer.com/article/10.1007/s42600-020-00105-4)


4. [Using machine learning to draw inferences from pass location data in soccer](https://onlinelibrary.wiley.com/doi/abs/10.1002/sam.11318)
5. [Drout forecasting based on machine learning of remote sensing and long-range forecast data](https://www.researchgate.net/publication/307529324_DROUGHT_FORECASTING_BASED_ON_MACHINE_LEARNING_OF_REMOTE_SENSING_AND_LONG-RANGE_FORECAST_DATA)
6. [Learning Correlation Space for Time Series](https://arxiv.org/pdf/1802.03628.pdf)

Approaches and solutions:

6. [Machine Learning Approaches for Time Series. Part 1. LSTM](https://dida.do/blog/machine-learning-approaches-for-time-series#:~:text=In%20machine%20learning%2C%20there%20are,the%20data%20is%20represented%20at)
7. [Machine Learning Approaches for Time Series. Part 2. TCN](https://dida.do/blog/temporal-convolutional-networks-for-sequence-modeling)
8. [Machine Learning Approaches for Time Series. Part 3. Beat tracking algorithm](https://dida.do/blog/beat-tracking-with-deep-neural-networks)
