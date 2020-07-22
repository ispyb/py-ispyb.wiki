
```
Project ispyb_ssx {
  database_type: 'MySQL'
  Note: 'Database description for ISPyB SSX service'
}

Table CrystalSlurry {
  crystalSlurryId int [pk, unique, increment]
  name varchar(255)
  crystal int [not null, note:'refers to BLSample.Crystal']
  crystalSizeDistribution int
  crystalDensity float [note: '1/mm3']
  bufferId float [note:'reference to Buffer.bufferId']
  micrographId int [not null, ref: - Micrograph.micrographId]
  
  Note: 'Describes sample as delivered to the beamline'
}

Table SampleStock {
  sampleStockId int [pk, unique, increment]
  name varchar(255) [not null]
  crystalSlurryId int [not null, ref: - CrystalSlurry.crystalSlurryId]
  concentrationFactor float [not null]
  crystalDensity float [not null]
  additiveId int [note: 'reference to Additive.additiveId']
  note varchar(255)
  
  Note: 'Describes sample prepared for loading on delivery device'
}

Table CrystalSizeDistribution {
  crystalSizeDistributionId int [pk, unique, increment]
  crystalHabit varchar(255)
  characteristicDimensions float
  minDimension varchar(255) [note: 'comma separated floats']
  maxDimension float [note: 'comma separated floats']

  Note: 'describes crystal mixture in suspension'
}

Table Micrograph {
  micrographId int [pk, unique, increment]
  url varchar(255)
  objectSidePixelSize varchar(255) [note: 'comma separated two floats']
  description varchar(255)
}

Table LoadedSample {
  loadedSampleId int [pk, unique, increment]
  name varchar(255) [note: 'to be used as part of the image and processing file names
']
  sampleStock int
  sampleDeliveryDevice int
  loadingPattern int
  description text
}

Table DataAcquisition {
  dataAcquisitionId int [pk, unique, increment]
  dataCollectionId int [note: 'reference to DataCollection.dataCollectionId']
  experimentalPlanId int [ref: - ExperimentalPlan.experimentalPlanId]
  shortList varchar(255) [note: 'url to shorlist file']
  autoprocessingProgrammId int [note: 'reference to AutoProcProgram.autoProcProgramId']
}

Table DataSet {
  dataSetId int [pk, unique, increment]
  name varchar(255)
  dataAcquisitionId int [ref: < DataAcquisition.dataAcquisitionId]
}

Table ExperimentalPlan {
  experimentalPlanId int [pk, unique, increment]
  name varchar(255)
  numberOfRepetitions int [note: 'for micro-fluidic, jet, tape but not for chip']
  period float [note: 'seconds but unknown/self adjusting for chip']
  masterTrigger int
  repeatedSequenceId int [ref: - RepeatedSequence.repeatedSequenceId]
}

Table RepeatedSequence {
  repeatedSequenceId int [pk, unique, increment]
  name varchar(255)
}

Table RepeatedSequenceHasExcitation {
  repeatedSequenceHasExcitationId int [pk, unique, increment]
  timedExcitationId int
  timedXrayExposure int
  timedXrayDetection int
}

Table TimedSequence {
  timedSequenceId int [pk, unique, increment]
  name varchar(255)
  timeOn float [note: 'sec']
  timeOff float [note: 'sec']
  nameInShortlist varchar(255)
  triggerDevice varchar(255) 
}

Table TimedExcitation {
  timedExcitationId int [pk, unique, increment]
  name varchar(255)
  timedSequenceId int [ref: - TimedSequence.timedSequenceId]
  ssxExcitation varchar(255)
}

Table TimedXrayExposure {
  timedXrayExposureId int [pk, unique, increment]
  name varchar(255)
  timedSequenceId int [ref: - TimedSequence.timedSequenceId]
  timedBunches varchar(255)
  shutter varchar(255)
}

Table TimedXrayDetection {
  timedXrayDetectionId int [pk, unique, increment]
  name varchar(255)
  timedSequenceId int [ref: - TimedSequence.timedSequenceId]
  numberOfInternalTriggers int
  internalTriggerPeriod int
  internalGateDuration int
}
```



