SYS.SMON_SCN_TIME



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


