This page contains definition of major work flows and details of key data flows in sdLitica platform.

At a glance, information flows can be depicted with following schema:
![Solution High-level overview](https://github.com/sdLiticaProject/docs/raw/master/schemas/export/sdLitica-InformationModel.png )

There are two kinds on onformation flows that can be accepted by sdLitica platform:
1. Time-series snapshots - when data uploaded to the cloud as a fixed time-series dump with start and end. This can be a JSON or CSV file of somesing else.
2. Stream of time-seried data. For exaple, this can be a results of long running model execution or monitoring of some IoT-enabled system.

When time-series arrives to the cloud, first of all they are passed to data mapper. Data mapper allows to turn some free-form incoming data into standartized time-series according to pre-defined rules for this particular snapshot or stream.

After normalization, time-series data is stored in specializad database. There is a variety of databases from which we can pick one.

In case of time-series snapshots, when time-series uploaded to the service various analytics mechanisms can be applied to it.

In case of streamed data, which are also stored in time-series storage as an extension to the analysis of what is present in storage, end-user can configure number of anaytic processorts which will do analysis on streamed data on the fly.