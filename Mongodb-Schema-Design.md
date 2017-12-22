```yaml
Experiment:
  _id: str
  name: str
  isDelete: bool
  description: str

Attachment:
  _id: str
  file: FileObject
  content: str
  expId: str => (Experiment._id)

Comment: 
  _id: str
  expId: str => (Experiment._id)
  description: str


Parameter:
  _id: str
  key: str
  value: str
  expId: str
  rawLogId: str


RawLog:
  _id: str
  data: str
  loggerName: str
  level: enum # info/debug/critical/error/danger
  expId: str

//

MetricIndex:
  _id: str
  epoch: number
  batch: number
  metricIdList: list of str => Metric._id
  expId: str
  rawLogId: str => RawLog._id

Metric:
  _id: str
  key: str
  value: number
  expId: str
  mode: enum # train/validation/test

```