Project ispyb_ssx {
  database_type: 'MySQL'
  Note: 'Database description for ISPyB SSX service'
}

Table CrystalSlurry {
  crystalSlurryId int [pk, unique, increment]
  name varchar(255)
  crystalId int [not null, note:'refers to BLSample.Crystal']
  crystalSizeDistributionId int [ref: - CrystalSizeDistribution.crystalSizeDistributionId]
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
  name varchar(255) [note: 'to be used as part of the image and processing file names']
  sampleStockId int [ref: - SampleStock.sampleStockId]
  sampleDeliveryDeviceId int [ref: - SampleDeliveryDevice.sampleDeliveryDeviceId]
  loadingPattern int
  description text
}

Table SsxDataAcquisition {
  ssxDataAcquisitionId int [pk, unique, increment]
  loadedSampleId int [not null, ref: - LoadedSample.loadedSampleId]
  dataCollectionId int [not null, note: 'reference to DataCollection.dataCollectionId']
  experimentalPlanId int [not null, ref: - ExperimentalPlan.experimentalPlanId]
  shortList varchar(255) [not null, note: 'url to shorlist file']
  autoprocessingProgrammId int [note: 'reference to AutoProcProgram.autoProcProgramId']
}

Table DataSet {
  dataSetId int [pk, unique, increment]
  name varchar(255) [not null]
  ssxDataAcquisitionId int [ref: - SsxDataAcquisition.ssxDataAcquisitionId]
  mergedResults varchar(255)
}

Table ExperimentalPlan {
  experimentalPlanId int [pk, unique, increment]
  name varchar(255)
  numberOfRepetitions int [note: 'for micro-fluidic, jet, tape but not for chip']
  period float [note: 'seconds but unknown/self adjusting for chip']
  masterTriggerId int [ref: - MasterTrigger.masterTriggerId]
  repeatedSequenceId int [not null, ref: - RepeatedSequence.repeatedSequenceId]
}

enum sampleDeliveryDeviceTypeEnum {
  photoChip
  microFluidics
  viscoousJet
  tapeDevice
}

enum holePatternEnum {
    8x8
    20x20
}

Table SampleDeliveryDevice {
  sampleDeliveryDeviceId int [pk, unique, increment]
  type sampleDeliveryDeviceTypeEnum
  model varchar(255)
  holePattern holePatternEnum
  loadingProtocol varchar(255)
  temperature float
  humidity float
  geometry varchar(255)
  speed float(255)
}

Table MasterTrigger {
  masterTriggerId int [pk, unique, increment]
  nameInShortlist varchar(255)
  triggerDevice int
  description varchar(255)
}

Table RepeatedSequence {
  repeatedSequenceId int [pk, unique, increment]
  name varchar(255)
}

Table RepeatedSequenceHasAction {
  repeatedSequenceHasActionId int [pk, unique, increment]
  repeatedSequenceId int [ref: - RepeatedSequence.repeatedSequenceId]
  timedExcitationId int [ref: - TimedExcitation.timedExcitationId]
  timedXrayExposureId int [ref: - TimedXrayExposure.timedXrayExposureId]
  timedXrayDetectionId int [ref: - TimedXrayDetection.timedXrayDetectionId]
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
