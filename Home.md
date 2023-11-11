SYS.SMON_SCN_TIME

@VV：帮确定下字段类型：

FABRCPRECIPECHAMBERFLOW ->CHAMBERFLOWMODE

FABEQPEQUIPMENTTXT -》ISENABLENTBLOADPORT，ISNTBTYPE
 
----
@尋音

<img width="788" alt="image" src="https://github.com/louisdai/louis/assets/10142538/76b8ed64-f9de-465c-9170-82c0cc5d3377">
<img width="813" alt="image" src="https://github.com/louisdai/louis/assets/10142538/1db3237d-87d6-4d88-ace3-11a599e7143b">

｜｜｜｜
｜--｜--｜--｜--｜
｜FwWipTransaction｜SYSID｜FabLotExt | PARENT |
｜FabinQTimeProcess｜SYSID｜FWLOT｜SYSID


---
ALTER TABLE IF EXISTS "IPF_CONFIG_REPORTER" ADD COLUMN "RUNNING_STATE" VARCHAR(64) DEFAULT 'START_SERVE';
COMMENT ON COLUMN "IPF_CONFIG_REPORTER"."RUNNING_STATE" IS 'reporter停启用状态';

2000 TPS
---

TableName | 3Job |   | 3Job |   | 3Job |   | 3Job
-- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FwEqpCurrentState | C | FWPRODUCTVERSION | C
FabComponentExt | A | FwWipStep | B | FwWipTransaction | C | FabRcpRecipeChamberFlow | C
FwEqpEquipment | A | FabRunWaferChamber | B | FwComponent | C | FWSTEPVERSION | C
FabEqpCurrentStateExt | A | FabRunCard_N2M | B | FabRunInfo | C | FABEQPTYPEEXT | C
FabWipstepExt | A | FWHOLDRELEASE | B | FWLOT_PN2M | C | FabRcpRecipe_N2M | C
FabRcdStepInfo | A | FabRcdWaferGroup_N2M | B | FabLotCarrierExt | C | FabEqpEquipmentExt | C
FabRcdStepSeqInfo | A | FabRcdLotList | B | FwInvMaterialPropertyExt | C | FABEQPRESERVEDONNCONFIG | C
FabFutureAction | A | FabRcdWaferGroup | B | FabRunCard | C | FABEQPCAPABILITY | C
FabRcpRecipe | A | FabInPilotProcess | B | FABPILOTHISTORY | C | FWPROCESSPLAN | C
  |   | FabCrossFabLotInfoMid | B | FabInQTimeProcess | C | FWEQPTYPE | C
  |   | FabEqpMonitorProcess | B | FabEqpSeasonProcess | C | FabRcdLithoParaInfo | C
  |   | FABEQPSTATEEXT | B | FWPRODUCT | C | FABPRODUCTEXT | C
  |   | FABPROCESSPLANEXT | B | FABEQPEQUIPMENTCAEXT | C | FABMARKLOT | C
  |   | FWEQPSTATE | B | FABSTEPVERSIONEXT | C | FABTRACKINGQUEUE | C
  |   | FWPRODUCTVERSION_N2M | B | FABTRACKINGQUEUEOBJECT | C | FWPRODUCT_N2M | C

-----

TableName | 5Job |   | 5Job |   | 5Job |   | 5Job |   | 5Job
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FabRunCard_N2M | C | FabComponentExt | D | FwEqpEquipment | E
FabRcdStepInfo | A | FabRcdWaferGroup_N2M | B | FabInPilotProcess | C | FabEqpCurrentStateExt | D | FabWipstepExt | E
FabRcdStepSeqInfo | A | FabRcdLotList | B | FwEqpCurrentState | C | FabRcpRecipe | D | FabFutureAction | E
FabCrossFabLotInfoMid | A | FABPROCESSPLANEXT | B | FwWipTransaction | C | FwWipStep | D | FabRunWaferChamber | E
FwComponent | A | FWEQPSTATE | B | FabLotCarrierExt | C | FabEqpMonitorProcess | D | FWHOLDRELEASE | E
FabInQTimeProcess | A | FabRunInfo | B | FwInvMaterialPropertyExt | C | FWLOT_PN2M | D | FabRcdWaferGroup | E
FWSTEPVERSION | A | FABPILOTHISTORY | B | FWPRODUCT | C | FabRunCard | D | FABEQPSTATEEXT | E
FABEQPTYPEEXT | A | FabEqpSeasonProcess | B | FWPRODUCTVERSION | C | FABTRACKINGQUEUEOBJECT | D | FWPRODUCTVERSION_N2M | E
FabRcdLithoParaInfo | A | FabRcpRecipeChamberFlow | B | FabEqpEquipmentExt | C | FABEQPRESERVEDONNCONFIG | D | FABEQPEQUIPMENTCAEXT | E
FABPRODUCTEXT | A | FabRcpRecipe_N2M | B | FWEQPTYPE | C | FWPROCESSPLAN | D | FABSTEPVERSIONEXT | E
  |   |   |   | FABMARKLOT | C | FABTRACKINGQUEUE | D | FABEQPCAPABILITY | E
  |   |   |   |   |   |   |   | FWPRODUCT_N2M | E

---



TableName | 7Job |   | 7Job |   | 7Job |   | 7Job
-- | -- | -- | -- | -- | -- | -- | --
FabInQTimeProcess | A | FablotExt | B | FWPRODUCT | C | FwComponent | D
FABPROCESSPLANEXT | A | FABMARKLOT | B | FabEqpEquipmentExt | C | FabRunInfo | D
FabRunCard_N2M | A | FWLOT_PN2M | B | FwWipStep | C | FabRcpRecipe_N2M | D
FwEqpCurrentState | A | FabWipstepExt | B | FabEqpMonitorProcess | C | FwInvMaterialPropertyExt | D
FabLotCarrierExt | A | FABEQPSTATEEXT | B | FabRunCard | C | FWPRODUCTVERSION | D
FABEQPRESERVEDONNCONFIG | A |   |   | FWPROCESSPLAN | C | FabRunWaferChamber | D
FABTRACKINGQUEUE | A |   |   | FwEqpEquipment | C | FABEQPEQUIPMENTCAEXT | D
  |   |   |   | FWHOLDRELEASE | C | FABEQPCAPABILITY | D
---



FWEQPSTATE | E | FabRcdStepSeqInfo | F | Fwlot | G
-- | -- | -- | -- | -- | --
FabEqpSeasonProcess | E | FabCrossFabLotInfoMid | F | FabRcdStepInfo | G
FabRcpRecipeChamberFlow | E | FABEQPTYPEEXT | F | FWSTEPVERSION | G
FabInPilotProcess | E | FabRcdLithoParaInfo | F | FABPRODUCTEXT | G
FabComponentExt | E | FabRcdLotList | F | FabRcdWaferGroup_N2M | G
FabRcpRecipe | E | FwWipTransaction | F | FABPILOTHISTORY | G
  |   | FabEqpCurrentStateExt | F | FWEQPTYPE | G
  |   | FabFutureAction | F | FABTRACKINGQUEUEOBJECT | G
  |   | FabRcdWaferGroup | F | FABSTEPVERSIONEXT | G
  |   | FWPRODUCTVERSION_N2M | F |   |  
  |   | FWPRODUCT_N2M | F |   |  


-----


3000 TPS
----



TableName | 3Job |   | 3Job |   | 3Job |   | 3Job
-- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FwEqpCurrentState | C | FWPRODUCTVERSION | C
FabComponentExt | A | FwWipStep | B | FwWipTransaction | C | FabRcpRecipeChamberFlow | C
FwEqpEquipment | A | FabRunWaferChamber | B | FwComponent | C | FWSTEPVERSION | C
FabEqpCurrentStateExt | A | FabRunCard_N2M | B | FabRunInfo | C | FABEQPTYPEEXT | C
FabWipstepExt | A | FWHOLDRELEASE | B | FWLOT_PN2M | C | FabRcpRecipe_N2M | C
FabRcdStepInfo | A | FabRcdWaferGroup_N2M | B | FabLotCarrierExt | C | FabEqpEquipmentExt | C
FabRcdStepSeqInfo | A | FabRcdLotList | B | FwInvMaterialPropertyExt | C | FABEQPRESERVEDONNCONFIG | C
FabFutureAction | A | FabRcdWaferGroup | B | FabRunCard | C | FABEQPCAPABILITY | C
FabRcpRecipe | A | FabInPilotProcess | B | FABPILOTHISTORY | C | FWPROCESSPLAN | C
  |   | FabCrossFabLotInfoMid | B | FabInQTimeProcess | C | FWEQPTYPE | C
  |   | FabEqpMonitorProcess | B | FabEqpSeasonProcess | C | FabRcdLithoParaInfo | C
  |   | FABEQPSTATEEXT | B | FWPRODUCT | C | FABPRODUCTEXT | C
  |   | FABPROCESSPLANEXT | B | FABEQPEQUIPMENTCAEXT | C | FABMARKLOT | C
  |   | FWEQPSTATE | B | FABSTEPVERSIONEXT | C | FABTRACKINGQUEUE | C
  |   | FWPRODUCTVERSION_N2M | B | FABTRACKINGQUEUEOBJECT | C | FWPRODUCT_N2M | C


----




TableName | 5Job |   | 5Job |   | 5Job |   | 5Job |   | 5Job
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FabRunCard_N2M | C | FabComponentExt | D | FwEqpEquipment | E
FabRcdStepInfo | A | FabRcdWaferGroup_N2M | B | FabInPilotProcess | C | FabEqpCurrentStateExt | D | FabWipstepExt | E
FabRcdStepSeqInfo | A | FabRcdLotList | B | FwEqpCurrentState | C | FabRcpRecipe | D | FabFutureAction | E
FabCrossFabLotInfoMid | A | FABPROCESSPLANEXT | B | FwWipTransaction | C | FwWipStep | D | FabRunWaferChamber | E
FwComponent | A | FWEQPSTATE | B | FabLotCarrierExt | C | FabEqpMonitorProcess | D | FWHOLDRELEASE | E
FabInQTimeProcess | A | FabRunInfo | B | FwInvMaterialPropertyExt | C | FWLOT_PN2M | D | FabRcdWaferGroup | E
FWSTEPVERSION | A | FABPILOTHISTORY | B | FWPRODUCT | C | FabRunCard | D | FABEQPSTATEEXT | E
FABEQPTYPEEXT | A | FabEqpSeasonProcess | B | FWPRODUCTVERSION | C | FABTRACKINGQUEUEOBJECT | D | FWPRODUCTVERSION_N2M | E
FabRcdLithoParaInfo | A | FabRcpRecipeChamberFlow | B | FabEqpEquipmentExt | C | FABEQPRESERVEDONNCONFIG | D | FABEQPEQUIPMENTCAEXT | E
FABPRODUCTEXT | A | FabRcpRecipe_N2M | B | FWEQPTYPE | C | FWPROCESSPLAN | D | FABSTEPVERSIONEXT | E
  |   |   |   | FABMARKLOT | C | FABTRACKINGQUEUE | D | FABEQPCAPABILITY | E
  |   |   |   |   |   |   |   | FWPRODUCT_N2M | E

---



TableName | 7Job |   | 7Job |   | 7Job |   | 7Job |   | 7Job
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FwComponent | C | FABPRODUCTEXT | D | FabCrossFabLotInfoMid | E
FabRcdStepInfo | A | FWLOT_PN2M | B | FabRcpRecipeChamberFlow | C | FabRcdLotList | D | FabRcpRecipe_N2M | E
FABEQPTYPEEXT | A | FWPROCESSPLAN | B | FwEqpCurrentState | C | FabRunInfo | D | FWPRODUCT | E
FabRcdWaferGroup_N2M | A | FABTRACKINGQUEUE | B | FabLotCarrierExt | C | FabEqpSeasonProcess | D | FabComponentExt | E
FWEQPSTATE | A | FabWipstepExt | B | FWPRODUCTVERSION | C | FabEqpEquipmentExt | D | FabEqpCurrentStateExt | E
FABPILOTHISTORY | A |   |   | FabEqpMonitorProcess | C | FwWipStep | D | FABTRACKINGQUEUEOBJECT | E
FWEQPTYPE | A |   |   |   |   | FabRunCard | D | FabRunWaferChamber | E
FABEQPSTATEEXT | A |   |   |   |   | FABEQPRESERVEDONNCONFIG | D |   |  
FABSTEPVERSIONEXT | A |   |   |   |   | FabRcdWaferGroup | D |   |  
FABEQPCAPABILITY | A |   |   |   |   | FABEQPEQUIPMENTCAEXT | D |   |  
  |   |   |   |   |   | FWPRODUCT_N2M | D |   |  


----



FabInQTimeProcess | F | FabRcdStepSeqInfo | G
-- | -- | -- | --
FWSTEPVERSION | F | FabRcdLithoParaInfo | G
FABPROCESSPLANEXT | F | FwInvMaterialPropertyExt | G
FabRunCard_N2M | F | FABMARKLOT | G
FabInPilotProcess | F | FwEqpEquipment | G
FwWipTransaction | F | FabFutureAction | G
FabRcpRecipe | F | FWHOLDRELEASE | G
FWPRODUCTVERSION_N2M | F |   |  
---

4500 TPS
----



TableName | 3Job |   | 3Job |   | 3Job |   | 3Job
-- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FwEqpCurrentState | C | FWPRODUCTVERSION | C
FabComponentExt | A | FwWipStep | B | FwWipTransaction | C | FabRcpRecipeChamberFlow | C
FwEqpEquipment | A | FabRunWaferChamber | B | FwComponent | C | FWSTEPVERSION | C
FabEqpCurrentStateExt | A | FabRunCard_N2M | B | FabRunInfo | C | FABEQPTYPEEXT | C
FabWipstepExt | A | FWHOLDRELEASE | B | FWLOT_PN2M | C | FabRcpRecipe_N2M | C
FabRcdStepInfo | A | FabRcdWaferGroup_N2M | B | FabLotCarrierExt | C | FabEqpEquipmentExt | C
FabRcdStepSeqInfo | A | FabRcdLotList | B | FwInvMaterialPropertyExt | C | FABEQPRESERVEDONNCONFIG | C
FabFutureAction | A | FabRcdWaferGroup | B | FabRunCard | C | FABEQPCAPABILITY | C
FabRcpRecipe | A | FabInPilotProcess | B | FABPILOTHISTORY | C | FWPROCESSPLAN | C
  |   | FabCrossFabLotInfoMid | B | FabInQTimeProcess | C | FWEQPTYPE | C
  |   | FabEqpMonitorProcess | B | FabEqpSeasonProcess | C | FabRcdLithoParaInfo | C
  |   | FABEQPSTATEEXT | B | FWPRODUCT | C | FABPRODUCTEXT | C
  |   | FABPROCESSPLANEXT | B | FABEQPEQUIPMENTCAEXT | C | FABMARKLOT | C
  |   | FWEQPSTATE | B | FABSTEPVERSIONEXT | C | FABTRACKINGQUEUE | C
  |   | FWPRODUCTVERSION_N2M | B | FABTRACKINGQUEUEOBJECT | C | FWPRODUCT_N2M | C


----



TableName | 5Job |   | 5Job |   | 5Job |   | 5Job |   | 5Job
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Fwlot | A | FablotExt | B | FabRunCard_N2M | C | FabComponentExt | D | FwEqpEquipment | E
FabRcdStepInfo | A | FabRcdWaferGroup_N2M | B | FabInPilotProcess | C | FabEqpCurrentStateExt | D | FabWipstepExt | E
FabRcdStepSeqInfo | A | FabRcdLotList | B | FwEqpCurrentState | C | FabRcpRecipe | D | FabFutureAction | E
FabCrossFabLotInfoMid | A | FABPROCESSPLANEXT | B | FwWipTransaction | C | FwWipStep | D | FabRunWaferChamber | E
FwComponent | A | FWEQPSTATE | B | FabLotCarrierExt | C | FabEqpMonitorProcess | D | FWHOLDRELEASE | E
FabInQTimeProcess | A | FabRunInfo | B | FwInvMaterialPropertyExt | C | FWLOT_PN2M | D | FabRcdWaferGroup | E
FWSTEPVERSION | A | FABPILOTHISTORY | B | FWPRODUCT | C | FabRunCard | D | FABEQPSTATEEXT | E
FABEQPTYPEEXT | A | FabEqpSeasonProcess | B | FWPRODUCTVERSION | C | FABTRACKINGQUEUEOBJECT | D | FWPRODUCTVERSION_N2M | E
FabRcdLithoParaInfo | A | FabRcpRecipeChamberFlow | B | FabEqpEquipmentExt | C | FABEQPRESERVEDONNCONFIG | D | FABEQPEQUIPMENTCAEXT | E
FABPRODUCTEXT | A | FabRcpRecipe_N2M | B | FWEQPTYPE | C | FWPROCESSPLAN | D | FABSTEPVERSIONEXT | E
  |   |   |   | FABMARKLOT | C | FABTRACKINGQUEUE | D | FABEQPCAPABILITY | E
  |   |   |   |   |   |   |   | FWPRODUCT_N2M | E


----




TableName | 7Job |   | 7Job |   | 7Job |   | 7Job |   | 7Job
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
FabRcdStepSeqInfo | A | FABPRODUCTEXT | B | FabRcpRecipeChamberFlow | C | FABEQPTYPEEXT | D | FwComponent | E
FabRcdLotList | A | FablotExt | B | FwWipTransaction | C | FabRcdLithoParaInfo | D | FabInQTimeProcess | E
FabRunInfo | A | FABPROCESSPLANEXT | B | FabLotCarrierExt | C | FabInPilotProcess | D | FWPRODUCT | E
FwEqpCurrentState | A | FWLOT_PN2M | B | FabComponentExt | C | FwWipStep | D | FabEqpEquipmentExt | E
FabFutureAction | A | FabWipstepExt | B | FWPROCESSPLAN | C | FabEqpMonitorProcess | D | FabEqpCurrentStateExt | E
FabRcdWaferGroup | A |   |   |   |   | FabRunCard | D | FabRcpRecipe | E
FWPRODUCTVERSION_N2M | A |   |   |   |   | FABTRACKINGQUEUEOBJECT | D | FABTRACKINGQUEUE | E
FABEQPEQUIPMENTCAEXT | A |   |   |   |   | FWHOLDRELEASE | D | FwEqpEquipment | E
  |   |   |   |   |   | FABEQPSTATEEXT | D |   |  
  |   |   |   |   |   | FWPRODUCT_N2M | D |   |  

---



FWSTEPVERSION | F | Fwlot | G
-- | -- | -- | --
FWEQPSTATE | F | FabRcdStepInfo | G
FabEqpSeasonProcess | F | FabCrossFabLotInfoMid | G
FabRcpRecipe_N2M | F | FabRcdWaferGroup_N2M | G
FabRunCard_N2M | F | FABPILOTHISTORY | G
FwInvMaterialPropertyExt | F | FWEQPTYPE | G
FWPRODUCTVERSION | F | FABMARKLOT | G
FABEQPRESERVEDONNCONFIG | F | FABSTEPVERSIONEXT | G
FabRunWaferChamber | F |   |  
FABEQPCAPABILITY | F |   |  








