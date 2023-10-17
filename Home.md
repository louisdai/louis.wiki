                                                                                       
                                                                                       
```json                                                                                
                                                                                       
[                                                                                      
    {                                                                                  
        "tableName":"",                                                                
        "updateColumnName":"",                                                         
        "dataCountPerSecond":100,                                                      
        "durationTime":7600000,                                                        
        "delFilter": " SYSID like 'FA-%'",                                             
        "operationTypePercent":"",                                                     
        "ignoreColumns":[                                                              
                                                                                       
        ],                                                                             
        "defaultRuleColumns":[                                                         
            {                                                                          
                "columnName":"SYSID",                                                  
                "ruleName":"uuid",                                                     
                "param":{"prefix":"FA-"}                                               
            }                                                                          
        ]                                                                              
    }                                                                                  
]                                                                                      
```                                                                                    
                                                                                       
                                                                                       
tableName|2000|3000|4500                                                               
-- |-- | -- | --                                                                       
FwWipTransaction|186.3681386 | 117.755 | 176.6325                                      
FwWipStep|160.1563685 | 101.1933333 | 151.79                                           
FwProcessPlan|0.047480312 | 0.03 | 0.045                                               
FwLot_PN2M|22.53468371 | 14.23833333 | 21.3575                                         
FwLot|385.6720245 | 243.6833333 | 365.525                                              
FwInvMaterPorExt|6.380826395 | 4.031666667 | 6.0475                                    
Fwholdrelease|8.388188481 | 5.3 | 7.95                                                 
FwEqpEquiment|168.4179428 | 106.4133333 | 159.62                                       
FwEqpCurrentStep|218.3382155 | 137.955 | 206.9325                                      
FwComponent|10.62503874 | 6.713333333 | 10.07                                          
FabWipStepExt|66.14535042 | 41.79333333 | 62.69                                        
FabRunWaferCl...|174.4690448 | 110.2366667 | 165.355                                   
FabRunInfo|147.8853456 | 93.44 | 140.16                                                
FabRunCard_N2M|4.974881596 | 3.143333333 | 4.715                                       
FabRunCard|1.519369989 | 0.96 | 1.44                                                   
FabRopReciperChF|0.060669288 | 0.038333333 | 0.0575                                    
FabRepReq_N2M|0.036929132 | 0.023333333 | 0.035                                        
RopubfmGropu|0.089685034 | 0.056666667 | 0.085                                         
Fab....|0.356102341 | 0.225 | 0.3375                                                   
FabRcdWefmGroup|0.65944878 | 0.416666667 | 0.625                                       
FabRcdStepSeqInfo|0.435236195 | 0.275 | 0.4125                                         
FabRcdStepSeqInfo_N2M|0.656810985 | 0.415 | 0.6225                                     
FabRcdLotList|0.22157479 | 0.14 | 0.21                                                 
FabRcdLithParaInfo|0.440511785 | 0.278333333 | 0.4175                                  
FabProcessPlanExt|0.015826771 | 0.01 | 0.015                                           
FabPilotHistory|0.036929132 | 0.023333333 | 0.035                                      
FabMarkLot|0.137165346 | 0.086666667 | 0.13                                            
FabLotExt|0.509094458 | 0.321666667 | 0.4825                                           
FabLotCarrieExt|229.0291991 | 144.71 | 217.065                                         
FabInQTimeProcess|33.26259646 | 21.01666667 | 31.525                                   
FabInPilotProcess|5.16744064 | 3.265 | 4.8975                                          
FabFutureAction|3.088858085 | 1.951666667 | 2.9275                                     
FabEqpSeasonProcess|5.130511508 | 3.241666667 | 4.8625                                 
FabEqpSeasonProcess|1.213385755 | 0.766666667 | 1.15                                   
FabEqpMonitorProcess|2.007362086 | 1.268333333 | 1.9025                                
FabEqpEuqirmentExt|0.490629892 | 0.31 | 0.465                                          
FabEqpCurrentStateExt|135.2265668 | 85.44166667 | 128.1625                             
FabCompontExt|19.80456576 | 12.51333333 | 18.77                                        
                                                                                       
                                                                                       
                                                                                       
表名 | 字段名 | 转换类型 | ORACLE_TYPE | 主键 | 是否可为空 | 是否外键 | 长存环境是否有数据 | 样例 | 备注                
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- |                                      
FabRcdLithoParaInfo | sysId | String | VARCHAR2(45) | √ | × |  - |  - | uuid |         
-|ovlData | String | VARCHAR2(18) | × | √ |  - |  - |  - |                             
-|retideId | String | VARCHAR2(40) | × | √ | -  | -  |  - |                            
-|focus | String | VARCHAR2(40) | × | √ |  - | -  | -  |                               
-|focusStep | String | VARCHAR2(40) | × | √ | -  |-   |  - |                           
-|energy | String | VARCHAR2(40) | × | √ |  - |  - | -  |                              
-|energyStep | String | VARCHAR2(40) | × | √ |  - |-   | -  |                          
FabRcdStepInfo_NIM | sequence | Integer | Number(132) | √ | × |  - | -  | -  |         
-|fromId | String | VARCHAR2(45) | √ | × |   -|  - | -  |                              
-|linkName | String | VARCHAR2(45) | √ | × |  - |  - | -  |                            
-|keyData | String | VARCHAR2(45) | × | √ |  - | -  | -  |                             
-|toId | String | VARCHAR2(45) | × | √ |-   |   -| -  |                                
-|keyType | String | VARCHAR2(45) | × | √ |  - | -  | -  |                             
FabComponentEXT | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |               
-|nextStepSeq | String | VARCHAR2(255) | × | √ |   | × | null |                        
-|prevStepSeq | String | VARCHAR2(255) | × | √ |   | × | null |                        
-|prevStepPerReticleId | String | VARCHAR2(255) | × | √ |   | × | null |               
-|recipeName | String | VARCHAR2(255) | × | √ |   | × | null |                         
-|reticleFamily | String | VARCHAR2(255) | × | √ |   | × | null |                      
-|reticleId | String | VARCHAR2(255) | × | √ |   | × | null |                          
-|sourceLotId | String | VARCHAR2(255) | × | √ |   | × | null |                        
-|stepDescription | String | VARCHAR2(255) | × | √ |   | × | null |                    
-|waferPpid | String | VARCHAR2(255) | × | √ |   | × | null |                          
-|pmUsedCount | Integer | Number(132) | × | √ |   |   | 0 |                            
-|accumulatedReworkCount | Integer | Number(132) | × | √ |   |   | 0 |                 
-|alterStepCount | Integer | Number(132) | × | √ |   |   | 0 |                         
-|cleaningCount | Integer | Number(132) | × | √ |   |   | 0 |                          
-|fabFutureActions | Integer | Number(132) | × | √ |   |   | 0 |                       
-|thickness | Integer | Number(132) | × | √ |   |   | 0 |                              
-|totalReworkCount | Integer | Number(132) | × | √ |   |   | 0 |                       
-|totalUsedCount | Integer | Number(132) | × | √ |   |   | 0 |                         
-|usedCount | Integer | Number(132) | × | √ |   |   | 0 |                              
-|groupThickness | Integer | Number(132) | × | √ |   |   | 0 |                         
-|groupUsedCount | Integer | Number(132) | × | √ |   |   | 0 |                         
-|probingCount | Integer | Number(132) | × | √ |   |   | 0 |                           
-|dummyReUsedCount | Integer | Number(132) | × | √ |   |   | 0 |                       
-|lateStreworkPlanId | String | VARCHAR2(51) | × | √ |   | × | null |                  
-|prevParentRef | String | VARCHAR2(45) | × | √ |   | × | null |                       
-|prevStepHiStref | String | VARCHAR2(45) | × | √ |   | × | null |                     
-|aliasName | String | VARCHAR2(40) | × | √ |   | × | null |                           
-|currentPortId | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|destEqpName | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|destEqpPortId | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|destStockerId | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|destStockerPortId | String | VARCHAR2(40) | × | √ |   | × | null |                   
-|destSubarea | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|displayState | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|dummyChamberId | String | VARCHAR2(40) | × | √ |   | × | null |                      
-|edcPlanName | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|edcPlanRevision | String | VARCHAR2(40) | × | √ |   | × | null |                     
-|parent | String | VARCHAR2(45) | × | √ |   | × | null |                              
-|lastScrapHistory | String | VARCHAR2(46) | × | √ |   | × | null |                    
-|inQTimeFlag | String | CHAR(1) | × | √ |   | × | null |                              
-|extraStatus | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|futureActionGroup | String | VARCHAR2(40) | × | √ |   | × | null |                   
-|lastEqpName | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|monitorCycleStatus | String | VARCHAR2(40) | × | √ |   | × | null |                  
-|monitorStatus | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|nextResponseType | String | VARCHAR2(40) | × | √ |   | × | null |                    
-|nextStepPath | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|orignalsLotId | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|prevStepPerEqp | String | VARCHAR2(40) | × | √ |   | × | null |                      
-|prevPhysicalLocation | String | VARCHAR2(40) | × | √ |   | × | null |                
-|processSpeedByQTime | String | VARCHAR2(40) | × | √ |   | × | null |                 
-|requiredCapability | String | VARCHAR2(40) | × | √ |   | × | null |                  
-|reservedEqpName | String | VARCHAR2(40) | × | √ |   | × | null |                     
-|reserverdPortId | String | VARCHAR2(40) | × | √ |   | × | null |                     
-|resourceType | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|responsibleOwner | String | VARCHAR2(40) | × | √ |   | × | null |                    
-|reticleSet | String | VARCHAR2(40) | × | √ |   | × | null |                          
-|sourceComponentId | String | VARCHAR2(40) | × | √ |   | × | null |                   
-|subarea | String | VARCHAR2(40) | × | √ |   | × | null |                             
-|vendorId | String | VARCHAR2(40) | × | √ |   | × | null |                            
-|vendorLotId | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|dummyWaferLocation | String | VARCHAR2(40) | × | √ |   | × | null |                  
-|organizationId | String | VARCHAR2(40) | × | √ |   | × | null |                      
-|subinventorycode | String | VARCHAR2(40) | × | √ |   | × | null |                    
-|processFg | String | VARCHAR2(40) | × | √ |   | × | null |                           
-|bondedSlotId | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|bondedWaferId | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|dummyFirstUsedTime | String | VARCHAR2(18) | × | √ |   |   | YYYYMMDD.xxxxx |        
-|dcollRequiredFlag | String | CHAR(1) | × | √ |   |   | F/T |                         
-|flash | String | CHAR(1) | × | √ |   |   | F |                                       
-|inConStraint | String | CHAR(1) | × | √ |   |   | F |                                
-|inContamination | String | CHAR(1) | × | √ |   |   | F |                             
-|inFutureActionFlag | String | CHAR(1) | × | √ |   |   | F |                          
-|resourceKind | String | CHAR(1) | × | √ |   |   | F |                                
-|trackable | String | CHAR(1) | × | √ |   |   | F |                                   
-|reworedFlag | String | CHAR(1) | × | √ |   | × | null |                              
FabFutureAction | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |               
-|actionBriefComment | String | VARCHAR2(4000) | × | √ |   |   | 100ttn |              
-|actionDetailComment | String | VARCHAR2(4000) | × | √ |   |   | 8 |                  
-|stepHandle | String | VARCHAR2(255) | × | √ |   |   | xxx.1.xxx 数字 |                 
-|repositionHandle | String | VARCHAR2(255) | × | √ |   |   | 可null,同上 |               
-|returnStepHandle | String | VARCHAR2(255) | × | √ |   | × | null |                   
-|reasonOrComment | String | VARCHAR2(255) | × | √ |   |   | 11位，"CMP_SRC" |           
-|groupHisKey | String | VARCHAR2(255) | × | √ |   |   | split_20200506153620 |        
-|futureActionGroup | String | VARCHAR2(255) | × | √ |   | × | null |                  
-|adhocPlanGroup | String | VARCHAR2(255) | × | √ |   |   | A083165_2021052096073 |    
-|newAdhocPepth | Integer | Number(132) | × | √ |   |   | 0/1 |                        
-|newAdhocPlanGroup | String | VARCHAR2(255) | × | √ |   |   | A083165_2022052116000 | 
-|adhocDepth | Integer | Number(132) | × | √ |   |   | 0/1 |                           
-|planName | String | VARCHAR2(51) | × | √ |   |   | 8位 |                              
-|stepId | String | VARCHAR2(51) | × | √ |   |   | 8 |                                 
-|prePortType | String | VARCHAR2(40) | × | √ |   |   |   |                            
-|wipObject | String | VARCHAR2(45) | × | √ |   |   | uuid |                           
-|wipEvent | String | VARCHAR2(45) | × | √ |   |   | uuid |                            
-|wipobjectType | String | VARCHAR2(40) | × | √ |   |   | Lot |                        
-|productName | String | VARCHAR2(40) | × | √ |   |   | 5 |                            
-|adhocPlanName | String | VARCHAR2(40) | × | √ |   |   | 10 |                         
-|type | String | VARCHAR2(40) | × | √ |   |   | futureHold |                          
-|actionId | String | VARCHAR2(40) | × | √ |   | × | null |                            
-|newProductName | String | VARCHAR2(40) | × | √ |   |   | yo23c |                     
-|newPlanName | String | VARCHAR2(40) | × | √ |   |   | 8位 |                           
-|userId | String | VARCHAR2(40) | × | √ |   |   | E903559 |                           
-|actionCommentCode | String | VARCHAR2(40) | × | √ |   |   | futureHold |             
-|actionActivityOverride | String | VARCHAR2(40) | × | √ |   | × | null |              
-|ChildLotId | String | VARCHAR2(40) | × | √ |   | × | null |                          
-|productRevision | String | VARCHAR2(40) | × | √ |   |   | 0 |                        
-|planRevision | String | CHAR(10) | × | √ |   |   | 数字0-9 |                           
-|adhocPlanRevision | String | CHAR(10) | × | √ |   |   | 可空数字0-9 |                    
-|newProductRevision | String | CHAR(10) | × | √ |   |   | 0 |                         
-|newPlanRevision | String | CHAR(10) | × | √ |   |   | 0 |                            
-|performWipTransaction | String | CHAR(1) | × | √ |   |   | F |                       
-|iterateFlag | String | CHAR(1) | × | √ |   |   | F |                                 
-|keepUnitEndProcess | String | CHAR(1) | × | √ |   |   | F |                          
FabInPilotProcess | sysId | String | VARCHAR2(45) | × | × |   |   | uuid |             
-|pilotComment | String | VARCHAR2(4000) | × | √ |   |   | 20 |                        
-|pilotRecipeId | String | VARCHAR2(255) | × | √ |   |   | 20 |                        
-|pilotStepSeq | String | VARCHAR2(255) | × | √ |   |   | 6位 |                         
-|pilotAdhocPlanGroup | String | VARCHAR2(255) | × | √ |   | × | null |                
-|triggeringKey | String | VARCHAR2(255) | × | √ |   |   | MES_yyymmdd |               
-|usedRecipe | String | VARCHAR2(255) | × | √ |   |   | 250位 |                         
-|usedPpid | String | VARCHAR2(255) | × | √ |   |   |   |                              
-|pilotWaferCount | Integer | Number(132) | × | √ |   |   | 20 |                       
-|maxTryCount | Integer | Number(132) | × | √ |   |   | 1 |                            
-|currentTryCount | Integer | Number(132) | × | √ |   |   | 1 |                        
-|pilotAdhocDepth | Integer | Number(132) | × | √ |   |   | 0 |                        
-|usedRotateOrder | Integer | Number(132) | × | √ |   |   | -1 |                       
-|minWaferCountForFurnace | Integer | Number(132) | × | √ |   |   | -1 |               
-|pilotOrder | Integer | Number(132) | × | √ |   |   | 10 |                            
-|maxWaferCountForFurnace | Integer | Number(132) | × | √ |   |   | -1 |               
-|pilotProductId | String | VARCHAR2(51) | × | √ |   |   | xxx.1 |                     
-|pilotStepId | String | VARCHAR2(51) | × | √ |   |   | xxx.1 |                        
-|pilotLotSysId | String | VARCHAR2(45) | × | √ |   |   | uuid |                       
-|parentLotSysId | String | VARCHAR2(45) | × | √ |   |   | uuid |                      
-|futureHoldRef | String | VARCHAR2(45) | × | √ |   |   | uuid |                       
-|eqpType | String | VARCHAR2(40) | × | √ |   |   | 8 |                                
-|eqpName | String | VARCHAR2(40) | × | √ |   |   | 8 |                                
-|ChamberName | String | VARCHAR2(40) | × | √ |   |   | 8 |                            
-|headerName | String | VARCHAR2(40) | × | √ |   | × | null |                          
-|batchId | String | VARCHAR2(40) | × | √ |   | × | null |                             
-|pilotBatChId | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|pilotLotId | String | VARCHAR2(40) | × | √ |   |   | 8 |                             
-|parentLotId | String | VARCHAR2(40) | × | √ |   |   | 8 |                            
-|state | String | VARCHAR2(40) | × | √ |   |   | 8 |                                  
-|futureMergeRef | String | VARCHAR2(45) | × | √ |   |   |   |                         
-|lastUpdateUser | String | VARCHAR2(40) | × | √ |   |   | 8 |                         
-|pilotTyer | String | VARCHAR2(40) | × | √ |   |   | 8 |                              
-|carrierId | String | VARCHAR2(40) | × | √ |   |   | 8 |                              
-|site | String | VARCHAR2(40) | × | √ |   |   | A |                                   
-|triggeringOwner | String | VARCHAR2(40) | × | √ |   |   | MES_yyymmdd |              
-|usedRecipeType | String | VARCHAR2(40) | × | √ |   |   |   |                         
-|usedRecipeGroup | String | VARCHAR2(40) | × | √ |   |   |   |                        
-|usedLayoutRecipe | String | VARCHAR2(40) | × | √ |   | × | null |                    
-|createdDateTime | String | CHAR(18) | × | √ |   |   | 18位 |                          
-|modifiedDateTime | String | CHAR(18) | × | √ |   |   |   |                           
-|pilotResult | String | CHAR(10) | × | √ |   | × | null |                             
-|isWholeLotPilot | String | CHAR(1) | × | √ |   |   | T |                             
-|isBatChPilot | String | CHAR(1) | × | √ |   |   | F |                                
-|oosOccur | String | CHAR(1) | × | √ |   |   | F |                                    
-|oocOccur | String | CHAR(1) | × | √ |   |   | F |                                    
-|allowRunwithDiffPilotCoud | String | CHAR(1) | × | √ |   |   | F |                   
-|autoPilot | String | CHAR(1) | × | √ |   |   | F |                                   
-|autoPilotResultCheck | String | CHAR(1) | × | √ |   |   | F |                        
-|isLogicalSplit | String | CHAR(1) | × | √ |   |   | F |                              
-|isPhysicalSplit | String | CHAR(1) | × | √ |   |   | F |                             
FwComponent | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |                   
-|lotObject | String | VARCHAR2(45) | × | √ |   |   | uuid |                           
-|lastHistory | String | VARCHAR2(45) | × | √ |   | × | null |                         
-|wipStepRef | String | VARCHAR2(45) | × | √ |   | × | null |                          
-|holdState | String | VARCHAR2(45) | × | √ |   | × | null |                           
-|futureActions | Integer | Number(132) | × | √ |   |   | 0 |                          
-|reworkCounter | Integer | Number(132) | × | √ |   |   | 0 |                          
-|subComponentOty | Integer | Number(132) | × | √ |   |   | 0 |                        
-|extendedProperties | String | VARCHAR2(45) | × | √ |   |   | uuid |                  
-|physicalLocation | String | VARCHAR2(40) | × | √ |   | × | null |                    
-|lastLocation | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|planName | String | VARCHAR2(40) | × | √ |   | × | null |                            
-|productName | String | VARCHAR2(40) | × | √ |   | × | null |                         
-|componentId | String | VARCHAR2(40) | × | √ |   |   | 3位数字 |                         
-|status | String | VARCHAR2(40) | × | √ |   |   | normal |                            
-|position | String | VARCHAR2(40) | × | √ |   |   | 3位数字 |                            
-|originalParent | String | VARCHAR2(40) | × | √ |   |   | 8位 |                        
-|currentParent | String | VARCHAR2(40) | × | √ |   |   |   |                          
-|subComponentUnits | String | VARCHAR2(40) | × | √ |   | × | null |                   
-|trackOutTime | Instante | VARCHAR2(48) | × | √ |   |   | YYYYMMDD/ HH:mm:ss |        
-|planRevision | String | CHAR(10) | × | √ |   | × | null |                            
-|productRevision | String | CHAR(10) | × | √ |   |   | -1 |                           
FABEQPTYPEEXT | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |                 
-|sortKeys | String | VARCHAR2(255) | × | √ |   | × | null |                           
-|countOfFroutLot | Integer | Number(132) | × | √ |   |   | 0 |                        
-|parent | String | VARCHAR2(45) | × | √ |   |   | uuid |                              
-|dummyProduct | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|eqpDmkind | String | VARCHAR2(40) | × | √ |   | × | null |                           
-|seasonProduct | String | VARCHAR2(40) | × | √ |   | × | null |                       
-|defaulltArea | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|defaultSubArea | String | VARCHAR2(40) | × | √ |   | × | null |                      
-|eqpKind | String | VARCHAR2(40) | × | √ |   |   | 8 |                                
-|trackingUnit | String | VARCHAR2(40) | × | √ |   | × | null |                        
-|maxIdleTime | String | CHAR(18) | × | √ |   | × | null |                             
-|jobOutDispatCher | String | CHAR(10) | × | √ |   | × | null |                        
-|seasonEnable | String | CHAR(1) | × | √ |   |   | F |                                
-|useCellWeight | String | CHAR(1) | × | √ |   |   | F |                               
-|useConStraintFlag | String | CHAR(1) | × | √ |   |   | F |                           
-|useRecipeAsPpId | String | CHAR(1) | × | √ |   |   | F |                             
FABSTEPVERSTONEXT | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |             
 |allowCarrierType | String | VARCHAR2(100) | × | √ |   | × | null |                   
 |purageRecipe | String | VARCHAR2(255) | × | √ |   | × | null |                       
 |stepSkipControl | String | VARCHAR2(255) | × | √ |   | × | null |                    
 |defaultCycleTime | Integer | Number(132) | × | √ |   |   | 0 |                       
 |defaultProcessTime | Integer | Number(132) | × | √ |   |   | 0 |                     
 |defaultYield | Integer | Number(132) | × | √ |   |   | 0 |                           
 |QTimeLimit | Integer | Number(132) | × | √ |   |   | 0 |                             
 |parent | String | VARCHAR2(45) | × | √ |   |   | uuid |                              
 |defaultTooling | String | VARCHAR2(40) | × | √ |   | × | null |                      
 |edcType | String | VARCHAR2(40) | × | √ |   | × | null |                             
 |measureType | String | VARCHAR2(40) | × | √ |   | × | null |                         
 |requiredCapability | String | VARCHAR2(40) | × | √ |   |   |   |                     
 |sorterAction | String | VARCHAR2(40) | × | √ |   | × | null |                        
 |responsibleOwner | String | VARCHAR2(40) | × | √ |   | × | null |                    
 |stepGroup | String | VARCHAR2(40) | × | √ |   | × | null |                           
 |stepType | String | VARCHAR2(40) | × | √ |   |   |   |                               
 |n2PurgeFlag | String | CHAR(1) | × | √ |   | × | null |                              
 |fmlDataAttaChStep | String | CHAR(1) | × | √ |   |   | F |                           
FWSTEPVERSION | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |                 
 |description | String | VARCHAR2(255) | × | √ |   | × | null |                        
 |id | Integer | Number(132) | × | √ |   |   | 0 |                                     
 |iterateCount | Integer | Number(132) | × | √ |   |   | 1 |                           
 |partitionId | Integer | Number(132) | × | √ |   |   | 0 |                            
 |lastHistory | String | VARCHAR2(45) | × | √ |   |   | uuid |                         
 |extendedProperties | String | VARCHAR2(45) | × | √ |   |   | uuid |                  
 |owner | String | VARCHAR2(40) | × | √ |   |   |   |                                  
 |revstate | String | VARCHAR2(40) | × | √ |   |   |   |                               
 |stepName | String | VARCHAR2(40) | × | √ |   |   |   |                               
 |conStruct | String | VARCHAR2(40) | × | √ |   |   |   |                              
 |resourceType | String | VARCHAR2(40) | × | √ |   |   |   |                           
 |defaultSequence | String | VARCHAR2(40) | × | √ |   | × | null |                     
 |stageName | String | VARCHAR2(40) | × | √ |   | × | null |                           
 |stageNumber | String | VARCHAR2(40) | × | √ |   | × | null |                         
 |revision | String | CHAR(10) | × | √ |   |   | 0 |                                   
 |precedenceRule | String | CHAR(1) | × | √ |   |   |   |                              
 |validated | boolean | CHAR(1) | × | √ |   |   |   |                                  
 |resourceKind | boolean | CHAR(1) | × | √ |   |   |   |                               
 |waitOnUI | boolean | CHAR(1) | × | √ |   |   |   |                                   
 |componentTrack | boolean | CHAR(1) | × | √ |   |   |   |                             
 |overrideParentStage | boolean | CHAR(1) | × | √ |   |   |   |                        
FwInMaterialPropertyExt | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |       
 |edcPlanName | String | VARCHAR2(255) | × | √ |   |   |   |                           
 |specId | String | VARCHAR(200) | × | √ |   |   |   |                                 
 |cycleDay | Integer | Number(132) | × | √ |   |   |   |                               
 |cleanCount | Integer | Number(132) | × | √ |   |   |   |                             
 |irisWcOverride | Integer | Number(132) | × | √ |   |   |   |                         
 |irisWcRemainingUse | Integer | Number(132) | × | √ |   |   |   |                     
 |irisWcThresIndd | Integer | Number(132) | × | √ |   |   |   |                        
 |irisWcTotalUse | Integer | Number(132) | × | √ |   |   |   |                         
 |irisWaferCountForecast | Integer | Number(132) | × | √ |   |   |   |                 
 |madaLifeTime | Integer | Number(132) | × | √ |   |   |   |                           
 |pdCycleDay | Integer | Number(132) | × | √ |   |   |   |                             
 |pdWcOverride | Integer | Number(132) | × | √ |   |   |   |                           
 |pdWcRemainingua | Integer | Number(132) | × | √ |   |   |   |                        
 |pdWcThreshold | Integer | Number(132) | × | √ |   |   |   |                          
 |pdWcTotalUse | Integer | Number(132) | × | √ |   |   |   |                           
 |pdWafercutAhead | Integer | Number(132) | × | √ |   |   |   |                        
 |groupId | String | VARCHAR2(48) | × | √ |   |   |   |                                
 |parent | String | VARCHAR2(45) | × | √ |   |   |   |                                 
 |ITransaction | String | VARCHAR2(40) | × | √ |   |   |   |                           
 |product | String | VARCHAR2(40) | × | √ |   |   |   |                                
 |physicalLocation | String | VARCHAR2(40) | × | √ |   |   |   |                       
 |physicalStatus | String | VARCHAR2(40) | × | √ |   |   |   |                         
 |layerid | String | VARCHAR2(40) | × | √ |   |   |   |                                
 |versionppid | String | VARCHAR2(40) | × | √ |   |   |   |                            
 |departmentId | String | VARCHAR2(40) | × | √ |   |   |   |                           
 |sectionId | String | VARCHAR2(40) | × | √ |   |   |   |                              
 |sourceFrom | String | VARCHAR2(40) | × | √ |   |   |   |                             
 |usageType | String | VARCHAR2(40) | × | √ |   |   |   |                              
 |id | String | VARCHAR2(30) | × | √ |   |   |   |                                     
 |createTime | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |custormerCode | String | VARCHAR2(20) | × | √ |   |   |   |                          
 |eqpType | String | VARCHAR2(40) | × | √ |   |   |   |                                
 |futurePdDate | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |futurePdWarn | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |grade | String | VARCHAR2(20) | × | √ |   |   |   |                                  
 |hazeFlag | String | VARCHAR2(20) | × | √ |   |   |   |                               
 |hold | String | VARCHAR2(20) | × | √ |   |   |   |                                   
 |inspectionTime | String | VARCHAR2(20) | × | √ |   |   |   |                         
 |lLocationTm | String | VARCHAR2(20) | × | √ |   |   |   |                            
 |LspecialTm | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |lTransactionTm | String | VARCHAR2(20) | × | √ |   |   |   |                         
 |lastTrisTime | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |lastLocation | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |lastPdLot | String | VARCHAR2(20) | × | √ |   |   |   |                              
 |lastPdResult | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |lastPdTime | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |lastProcessTool | String | VARCHAR2(20) | × | √ |   |   |   |                        
 |maskLastSLTime | String | VARCHAR2(20) | × | √ |   |   |   |                         
 |overdureTime | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |owningSite | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |pdFlag | String | VARCHAR2(20) | × | √ |   |   |   |                                 
 |pellicleType | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |podCleanTime | String | VARCHAR2(20) | × | √ |   |   |   |                           
 |pdwaferCountForecast | Integer | Number(132) | × | √ |   |   |   |                   
 |purgeEnd | String | VARCHAR2(20) | × | √ |   |   |   |                               
 |purgeStart | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |qTimeBefEnd | String | VARCHAR2(20) | × | √ |   |   |   |                            
 |qTimeBefStart | String | VARCHAR2(20) | × | √ |   |   |   |                          
 |qTimeEnd | String | VARCHAR2(20) | × | √ |   |   |   |                               
 |qTimeStart | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |reticleType | String | VARCHAR2(20) | × | √ |   |   |   |                            
 |teChnology | String | VARCHAR2(20) | × | √ |   |   |   |                             
 |eLocation | String | VARCHAR2(20) | × | √ |   |   |   |                              
 |fabSite | String | VARCHAR2(20) | × | √ |   |   |   |                                
 |miscNO | String | VARCHAR2(20) | × | √ |   |   |   |                                 
 |specialFlag | String | VARCHAR2(20) | × | √ |   |   |   |                            
 |futureInspectionTime | Integer | Number(132) | × | √ |   |   |   |                   
 |maskCleanTime | Integer | Number(132) | × | √ |   |   |   |                          
 |inExposure | String | CHAR(10) | × | √ |   |   |   |                                 
 |shareToFab | String | VARCHAR2(5) | × | √ |   |   |   |                              
 |isused | String | CHAR(1) | × | √ |   |   |   |                                      
 | wstotalhold | Integer | Number(132) | × | √ |   |   |   |                           
  |purgeLimit | Integer | Number(132) | × | √ |   |   |   |                            
  |qTimeBefLimit | Integer | Number(132) | × | √ |   |   |   |                         
  |qTimeBefWarn | Integer | Number(132) | × | √ |   |   |   |                          
  |QTimeLimit | Integer | Number(132) | × | √ |   |   |   |                            
  |qTimeWarn | Integer | Number(132) | × | √ |   |   |   |                             
  |remountCut | Integer | Number(132) | × | √ |   |   |   |                            
  |remountWaferCount | Integer | Number(132) | × | √ |   |   |   |                     
  |wcOverride | Integer | Number(132) | × | √ |   |   |   |                            
  |wcRemainingUse | Integer | Number(132) | × | √ |   |   |   |                        
  |wcThreshold | Integer | Number(132) | × | √ |   |   |   |                           
  |waferCutWarn | Integer | Number(132) | × | √ |   |   |   |                          
  |waferCountForecast | Integer | Number(132) | × | √ |   |   |   |                    
  |totalWaferCount | Integer | Number(132) | × | √ |   |   |   |                       
  |maxlotCount | Integer | Number(132) | × | √ |   |   |   |                           
  |lotCount | Integer | Number(132) | × | √ |   |   |   |                              
  |lotCountBuffer | Integer | Number(132) | × | √ |   |   |   |                        
  |category | String | CHAR(48) | × | √ |   |   |   |                                  
  |purgeExpect | Integer | Number(132) | × | √ |   |   |   |                           
FABMARKLOT | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |                    
 |txnComment | String | VARCHAR2(1024) | × | √ |   |   |   |                           
 |eqpId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
 |lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
 |mark | String | VARCHAR2(40) | × | √ |   |   |   |                                   
 |userId | String | VARCHAR2(40) | × | √ |   |   |   |                                 
 |txnTime | String | VARCHAR2(18 | × | √ |   |   |   |                                 
FabRunWaferChamber | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |            
 |runPpId | String | VARCHAR2(255) | × | √ |   |   |   |                               
 |cjId | String | VARCHAR2(60) | × | √ |   |   |   |                                   
 |pjId | String | VARCHAR2(60 | × | √ |   |   |   |                                    
 |runInfoRef | String | VARCHAR2(45) | × | √ |   |   |   |                             
 |lotRef | String | VARCHAR2(45) | × | √ |   |   |   |                                 
 |waferRef | String | VARCHAR2(45) | × | √ |   |   |   |                               
 |eqpId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
 |lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
 |waferId | String | VARCHAR2(40) | × | √ |   |   |   |                                
 |ChamberId | String | VARCHAR2(40) | × | √ |   |   |   |                              
 |subChamberId | String | VARCHAR2(40) | × | √ |   |   |   |                           
 |slotId | String | VARCHAR2(40) | × | √ |   |   |   |                                 
 |arriveTimeStamp | String | VARCHAR2(40) | × | √ |   |   |   |                        
 |departureTimeStamp | String | VARCHAR2(40) | × | √ |   |   |   |                     
 |isCancelled | String | CHAR(1) | × | √ |   |   |   |                                 
 |fromJobOut | String | CHAR(1) | × | √ |   |   |   |                                  
FABEQPRESERVEDOWNCONFIG | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |       
 |area | String | VARCHAR2(40) | × | √ |   |   |   |                                   
 |eqptype | String | VARCHAR2(40) | × | √ |   |   |   |                                
 |eqpId |   | VARCHAR2(40) |   |   |   |   |   |                                       
 |conStructtype |   | VARCHAR2(40) |   |   |   |   |   |                               
 |userId |   | VARCHAR2(40) |   |   |   |   |   |                                      
 |state |   | VARCHAR2(40) |   |   |   |   |   |                                       
 |controlwip |   | CHAR(1) |   |   |   |   |   |                                       
 |starttime | Time | CHAR(18) | × | √ |   |   |   |                                    
 |endtime |   | CHAR(18) |   |   |   |   |   |                                         
 |waitendtime |   | CHAR(18) |   |   |   |   |   |                                     
 |holdruntime |   | CHAR(18) |   |   |   |   |   |                                     
 |createtime |   | CHAR(18) |   |   |   |   |   |                                      
 |modifytime |   | CHAR(18) |   |   |   |   |   |                                      
 |toeqpstate |   | VARCHAR2(40) |   |   |   |   |   |                                  
 |eqpcomment |   | VARCHAR2(500) |   |   |   |   |   |                                 
 |unloadreticle |   | CHAR(10) |   |   |   |   |   |                                   
FWLOT_PN2M | sequence | Integer | Number(132) | √ | × |   |   |   |                    
-|fromId | String | VARVARCHAR2(AR(45) |   |   |   |   |   |                           
-|linkName | String | VARCHAR2(20 |   |   |   |   |   |                                
-|valType | String | CHAR(4) |   |   |   |   |   |                                     
-|valData | String | VARCHAR2(255) |   |   |   |   |   |                               
-|keyData | String | VARCHAR2(255) |   |   |   |   |   |                               
-|keyDype | String | CHAR(4) |   |   |   |   |   |                                     
FABTRACKINGQUEUEOBJECT | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |        
-|trackingQueueRef | String | VARCHAR2(45) |   |   |   |   |   |                       
-|carrierId | String | VARCHAR2(40) |   |   |   |   |   |                              
-|carrierTyper | String | VARCHAR2(40) |   |   |   |   |   |                           
-|lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|lotType | String | VARCHAR2(40) |   |   |   |   |   |                                
-|inSqProcessFlag | String | VARCHAR2(40) |   |   |   |   |   |                        
FwWipTransaction | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |              
-|undoFlag | String | VARCHAR2(255) |   |   |   |   |   |                              
-|originalValue | String | VARCHAR2(255) |   |   |   |   |   |                         
-|newValue | String | VARCHAR2(255) |   |   |   |   |   |                              
-|stepHandleForUndo | String | VARCHAR2(255) |   |   |   |   |   |                     
-|endStepHandle | String | VARCHAR2(255) |   |   |   |   |   |                         
-|rejoinStepHandle | String | VARCHAR2(255) |   |   |   |   |   |                      
-|futureType | String | VARCHAR2(255) |   |   |   |   |   |                            
-|txnSequence | Integer | Number(132) | × | √ |   |   |   |                            
-|lotQtyIn | Integer | Number(132) | × | √ |   |   |   |                               
-|lotQtyOut | Integer | Number(132) | × | √ |   |   |   |                              
-|txnQty | Integer | Number(132) | × | √ |   |   |   |                                 
-|quantityOut | Integer | Number(132) | × | √ |   |   |   |                            
-|componentQtyAdded | Integer | Number(132) | × | √ |   |   |   |                      
-|quantityIn | Integer | Number(132) | × | √ |   |   |   |                             
-|componentQtyRemoved | Integer | Number(132) | × | √ |   |   |   |                    
-|consumeQty | Integer | Number(132) | × | √ |   |   |   |                             
-|transferQty | Integer | Number(132) | × | √ |   |   |   |                            
-|sCheduleVersion | Integer | Number(132) | × | √ |   |   |   |                        
-|stepId | String | VARCHAR2(51) |   |   |   |   |   |                                 
-|inStep | String | VARCHAR2(51) |   |   |   |   |   |                                 
-|reworkStep | String | VARCHAR2(51) |   |   |   |   |   |                             
-|mergeStepId | String | VARCHAR2(51) |   |   |   |   |   |                            
-|outStep | String | VARCHAR2(51) |   |   |   |   |   |                                
-|originalStep | String | VARCHAR2(51) |   |   |   |   |   |                           
-|newStep | String | VARCHAR2(51) |   |   |   |   |   |                                
-|newProduct | String | VARCHAR2(51) |   |   |   |   |   |                             
-|newPlan | String | VARCHAR2(51) |   |   |   |   |   |                                
-|futureHoldPlanId | String | VARCHAR2(51) |   |   |   |   |   |                       
-|futureHoldPStepId | String | VARCHAR2(51) |   |   |   |   |   |                      
-|clearFutureHoldPlanId | String | VARCHAR2(51) |   |   |   |   |   |                  
-|clearFutureHoldStepId | String | VARCHAR2(51) |   |   |   |   |   |                  
-|stepIdBeforeUndo | String | VARCHAR2(51) |   |   |   |   |   |                       
-|stepIdToUndo | String | VARCHAR2(51) |   |   |   |   |   |                           
-|stepIdAfterUndo | String | VARCHAR2(51) |   |   |   |   |   |                        
-|futurePlanId | String | VARCHAR2(51) |   |   |   |   |   |                           
-|futureStepId | String | VARCHAR2(51) |   |   |   |   |   |                           
-|lastTxnId | String | VARCHAR2(45) |   |   |   |   |   |                              
-|lotObject | String | VARCHAR2(45) |   |   |   |   |   |                              
-|txnComment | String | VARCHAR2(45) | × | √ |   |   |   |                             
-|parentTxn | String | VARCHAR2(45) |   |   |   |   |   |                              
-|wipStepRef | String | VARCHAR2(45) |   |   |   |   |   |                             
-|trackingId | String | VARCHAR2(45) |   |   |   |   |   |                             
-|bundleTxnId | String | VARCHAR2(45) |   |   |   |   |   |                            
-|holdRelease | String | VARCHAR2(45) |   |   |   |   |   |                            
-|receiveInfo | String | VARCHAR2(45) |   |   |   |   |   |                            
-|wipTxnToUndo | String | VARCHAR2(45) |   |   |   |   |   |                           
-|extendedProperties | String | VARCHAR2(45) |   |   |   |   |   |                     
-|activity | String | VARCHAR2(40) |   |   |   |   |   |                               
-|wipId | String | VARCHAR2(40) |   |   |   |   |   |                                  
-|userId | String | VARCHAR2(40) |   |   |   |   |   |                                 
-|associationId | String | VARCHAR2(40) |   |   |   |   |   |                          
-|trackingUnit | String | VARCHAR2(40) |   |   |   |   |   |                           
-|attribute | String | VARCHAR2(40) |   |   |   |   |   |                              
-|inLocation | String | VARCHAR2(40) |   |   |   |   |   |                             
-|path | String | VARCHAR2(40) |   |   |   |   |   |                                   
-|fromMaterial | String | VARCHAR2(40) |   |   |   |   |   |                           
-|fromLocation | String | VARCHAR2(40) |   |   |   |   |   |                           
-|toLocation | String | VARCHAR2(40) |   |   |   |   |   |                             
-|shipmentNumber | String | VARCHAR2(40) |   |   |   |   |   |                         
-|mainLotId | String | VARCHAR2(40) |   |   |   |   |   |                              
-|transferFromLotId | String | VARCHAR2(40) |   |   |   |   |   |                      
-|transferToLotId | String | VARCHAR2(40) |   |   |   |   |   |                        
-|undType | String | VARCHAR2(40) |   |   |   |   |   |                                
-|newLotId | String | VARCHAR2(40) |   |   |   |   |   |                               
-|oldLotId | String | VARCHAR2(40) |   |   |   |   |   |                               
-|componentId | String | VARCHAR2(40) |   |   |   |   |   |                            
-|sChedule | String | VARCHAR2(40) |   |   |   |   |   |                               
-|futureHoldId | String | VARCHAR2(40) |   |   |   |   |   |                           
-|shift | String | VARCHAR2(40) |   |   |   |   |   |                                  
-|txnTimeStamp | Instante | CHAR(18) | × | √ |   |   |   |                             
-|trackintime | Instante | CHAR(18) | × | √ |   |   |   |                              
-|lastTrackOut | Instante | CHAR(18) | × | √ |   |   |   |                             
FabInQTimeProcess | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |             
-|emailAddress | String | VARCHAR2(2000) |   |   |   |   |   |                         
-|usernameList | String | VARCHAR2(2000) |   |   |   |   |   |                         
-|phaseNo | String | VARCHAR2(2000) |   |   |   |   |   |                              
-|autoCallLevel | String | VARCHAR2(4000) |   |   |   |   |   |                        
-|reworkComment | String | VARCHAR2(255) | × | √ |   |   |   |                         
-|holdComment | String | VARCHAR2(255) | × | √ |   |   |   |                           
-|briefComment | String | VARCHAR2(255) | × | √ |   |   |   |                          
-|timeLimit | Integer | Number(132) | × | √ |   |   |   |                              
-|fromSubPlanRevision | Integer | Number(132) | × | √ |   |   |   |                    
-|stoppagetotalsecond | Integer | Number(132) | × | √ |   |   |   |                    
-|wipObjectSysId | String | VARCHAR2(45) |   |   |   |   |   |                         
-|qTimeRef | String | VARCHAR2(45) |   |   |   |   |   |                               
-|lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|wipObjectType | String | VARCHAR2(40) |   |   |   |   |   |                          
-|waferId | String | VARCHAR2(40) |   |   |   |   |   |                                
-|qTimeName | String | VARCHAR2(40) |   |   |   |   |   |                              
-|triggerPoint | String | VARCHAR2(40) |   |   |   |   |   |                           
-|startValidationPoint | String | VARCHAR2(40) |   |   |   |   |   |                   
-|endValidationPoint | String | VARCHAR2(40) |   |   |   |   |   |                     
-|currentActionType | String | VARCHAR2(40) |   |   |   |   |   |                      
-|userName | String | VARCHAR2(40) |   |   |   |   |   |                               
-|fromProductName | String | VARCHAR2(40) |   |   |   |   |   |                        
-|fromSubPlanName | String | VARCHAR2(40) |   |   |   |   |   |                        
-|fromStepName | String | VARCHAR2(40) |   |   |   |   |   |                           
-|fromStepSequence | String | VARCHAR2(40) | × | √ |   |   |   |                       
-|state | String | VARCHAR2(40) |   |   |   |   |   |                                  
-|reworkPlan | String | VARCHAR2(40) |   |   |   |   |   |                             
-|reworkCode | String | VARCHAR2(40) |   |   |   |   |   |                             
-|reasonCode | String | VARCHAR2(40) |   |   |   |   |   |                             
-|holdUser | String | VARCHAR2(40) |   |   |   |   |   |                               
-|department | String | VARCHAR2(40) |   |   |   |   |   |                             
-|section | String | VARCHAR2(40) |   |   |   |   |   |                                
-|holdUserTel | String | VARCHAR2(40) |   |   |   |   |   |                            
-|holdSponsor | String | VARCHAR2(40) |   |   |   |   |   |                            
-|holdSponsorTel | String | VARCHAR2(40) |   |   |   |   |   |                         
-|associatedqtime | String | VARCHAR2(40) |   |   |   |   |   |                        
-|startTimeStamp | Instante | CHAR(18) | × | √ |   |   |   |                           
-|pausestartdateTime | String | CHAR(18) |   |   |   |   |   |                         
-|ratio | String | CHAR(10) |   |   |   |   |   |                                      
-|minimumQTime | String | CHAR(1) |   |   |   |   |   |                                
-|intgernalQTime | String | CHAR(1) |   |   |   |   |   |                              
-|issuedRbFlag | String | CHAR(1) |   |   |   |   |   |                                
FABTRACKINGQUEUE | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |              
-|sgtComment | String | VARCHAR2(40) | × | √ |   |   |   |                             
-|queueId | String | VARCHAR2(40) |   |   |   |   |   |                                
-|queueType | String | VARCHAR2(40) |   |   |   |   |   |                              
-|queueSeq | String | VARCHAR2(40) |   |   |   |   |   |                               
-|queueStatus | String | VARCHAR2(40) |   |   |   |   |   |                            
-|productName | String | VARCHAR2(40) |   |   |   |   |   |                            
-|productVersion | String | VARCHAR2(40) |   |   |   |   |   |                         
-|stepName | String | VARCHAR2(40) |   |   |   |   |   |                               
-|setpSeq | String | VARCHAR2(40) |   |   |   |   |   |                                
-|eqpId | String | VARCHAR2(40) |   |   |   |   |   |                                  
-|protId | String | VARCHAR2(40) |   |   |   |   |   |                                 
-|recipe | String | VARCHAR2(40) |   |   |   |   |   |                                 
-|ppId | String | VARCHAR2(40) |   |   |   |   |   |                                   
-|reticle | String | VARCHAR2(40) |   |   |   |   |   |                                
-|issuedStepName | String | VARCHAR2(40) |   |   |   |   |   |                         
-|issuedStepSeq | String | VARCHAR2(40) |   |   |   |   |   |                          
-|preBatChId | String | VARCHAR2(40) |   |   |   |   |   |                             
-|preBatChLotCount | String | VARCHAR2(40) |   |   |   |   |   |                       
-|currentPreBatChLotCount | String | VARCHAR2(40) |   |   |   |   |   |                
-|userId | String | VARCHAR2(40) |   |   |   |   |   |                                 
-|createDateTime | String | CHAR(18) |   |   |   |   |   |                             
-|modifyDateTime | String | CHAR(18) |   |   |   |   |   |                             
FabEqpMonitorProcess | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |          
-|controlId | Integer | Number(132) | × | √ |   |   |   |                              
-|monitorRecipe | String | VARCHAR2(255) |   |   |   |   |   |                         
-|monitorPpid | String | VARCHAR2(255) |   |   |   |   |   |                           
-|sequence | Integer | Number(132) | √ | × |   |   |   |                               
-|repeat | Integer | Number(132) | × | √ |   |   |   |                                 
-|egpName | String | VARCHAR2(40) |   |   |   |   |   |                                
-|ChmberName | String | VARCHAR2(40) |   |   |   |   |   |                             
-|headerName | String | VARCHAR2(40) |   |   |   |   |   |                             
-|controlType | String | VARCHAR2(40) |   |   |   |   |   |                            
-|lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|state | String | VARCHAR2(40) |   |   |   |   |   |                                  
-|groupId | String | VARCHAR2(40) |   |   |   |   |   |                                
-|finish | String | VARCHAR2(40) | × | √ |   |   |   |                                 
-|quoniforSubPlan | String | VARCHAR2(40) |   |   |   |   |   |                        
-|reuseOnlyForSame | String | VARCHAR2(40) |   |   |   |   |   |                       
-|mergeOnlyToSame | String | VARCHAR2(40) |   |   |   |   |   |                        
-|monitorGroupingId | String | VARCHAR2(40) |   |   |   |   |   |                      
-|monitorSlotRange | String | VARCHAR2(40) |   |   |   |   |   |                       
-|poleFlag | String | VARCHAR2(40) |   |   |   |   |   |                               
-|processedTimeRef | String | VARCHAR2(18 |   |   |   |   |   |                        
-|useSameEgpInPost | String | CHAR(1) |   |   |   |   |   |                            
-|allowOtherEqp | String | CHAR(1) |   |   |   |   |   |                               
-|mergeToSameCount | String | CHAR(1) |   |   |   |   |   |                            
FabProductExt | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |                 
-|customerDeviceId | Integer | Number(132) | × | √ |   |   |   |                       
-|maxPmUsageCount | Integer | Number(132) | × | √ |   |   |   |                        
-|maxRecycleCount | Integer | Number(132) | × | √ |   |   |   |                        
-|maxUsageCount | Integer | Number(132) | × | √ |   |   |   |                          
-|maxWaferResistance | Integer | Number(132) | × | √ |   |   |   |                     
-|minWaferResistance | Integer | Number(132) | × | √ |   |   |   |                     
-|safetyInventory | Integer | Number(132) | × | √ |   |   |   |                        
-|targetGoodDie | Integer | Number(132) | × | √ |   |   |   |                          
-|waferStockLevel | Integer | Number(132) | × | √ |   |   |   |                        
-|parent | String | VARCHAR2(45) |   |   |   |   |   |                                 
-|bondingCarrierProduct | String | VARCHAR2(45) |   |   |   |   |   |                  
-|defaultSockerId | String | VARCHAR2(40) |   |   |   |   |   |                        
-|monitorResourceType | String | VARCHAR2(40) |   |   |   |   |   |                    
-|productGroup | String | VARCHAR2(40) |   |   |   |   |   |                           
-|responsibleOwner | String | VARCHAR2(40) |   |   |   |   |   |                       
-|startLocation | String | VARCHAR2(40) |   |   |   |   |   |                          
-|teChnology | String | VARCHAR2(40) |   |   |   |   |   |                             
-|zeroLayerProduct | String | VARCHAR2(40) |   |   |   |   |   |                       
-|shipTTcodePrefix | String | VARCHAR2(40) |   |   |   |   |   |                       
-|maxproductReworkCount | String | VARCHAR2(40) |   |   |   |   |   |                  
-|waferType | String | VARCHAR2(40) |   |   |   |   |   |                              
-|productType | String | VARCHAR2(40) |   |   |   |   |   |                            
-|isBondingCarrierProduct | String | VARCHAR2(40) |   |   |   |   |   |                
-|productCategory | String | VARCHAR2(10 |   |   |   |   |   |                         
-|transfercode | String | CHAR(8) |   |   |   |   |   |                                
-|waferRandomizeNeeded | String | CHAR(1) |   |   |   |   |   |                        
-|randomizeFlag | String | CHAR(1) |   |   |   |   |   |                               
-|shipAutoTransferLot | String | CHAR(1) |   |   |   |   |   |                         
-|isbondingproduct | String | CHAR(1) |   |   |   |   |   |                            
-|transfermap1to1 | String | CHAR(1) |   |   |   |   |   |                             
-|FabcrossFabLotinfoMid | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |       
-|transferId | String | VARCHAR2(45) |   |   |   |   |   |                             
-|lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|customerId | String | VARCHAR2(45) |   |   |   |   |   |                             
-|turnkey | String | VARCHAR2(45) |   |   |   |   |   |                                
-|shiprequirement | String | VARCHAR2(255) |   |   |   |   |   |                       
-|customercode | String | VARCHAR2(255) |   |   |   |   |   |                          
-|customercriteria | String | VARCHAR2(15) |   |   |   |   |   |                       
-|destination | String | VARCHAR2(10) |   |   |   |   |   |                            
-|lotQTY | String | VARCHAR2(6) |   |   |   |   |   |                                  
-|lotstatus | String | VARCHAR2(45) |   |   |   |   |   |                              
-|transferstatus | String | VARCHAR2(10 |   |   |   |   |   |                          
-|planstartDate | String | VARCHAR2(45) |   |   |   |   |   |                          
-|planduedate | String | VARCHAR2(45) |   |   |   |   |   |                            
-|Location | String | VARCHAR2(45) |   |   |   |   |   |                               
-|lotowner | String | VARCHAR2(45) |   |   |   |   |   |                               
-|lottype | String | VARCHAR2(6) |   |   |   |   |   |                                 
-|priority | String | VARCHAR2(6) |   |   |   |   |   |                                
-|userId | String | VARCHAR2(45) |   |   |   |   |   |                                 
-|costcenter | String | VARCHAR2(45) |   |   |   |   |   |                             
-|invertoryid | String | VARCHAR2(40)0 |   |   |   |   |   |                           
-|materialtype | String | VARCHAR2(45) |   |   |   |   |   |                           
-|wafertype | String | VARCHAR2(255) |   |   |   |   |   |                             
-|wafervendor | String | VARCHAR2(255) |   |   |   |   |   |                           
-|workOrder | String | VARCHAR2(255) |   |   |   |   |   |                             
-|grade | String | VARCHAR2(15) |   |   |   |   |   |                                  
-|startdate | String | VARCHAR2(45) |   |   |   |   |   |                              
-|lotComment | String | VARCHAR2(255) | × | √ |   |   |   |                            
-|coutaminationLevel | String | VARCHAR2(45) |   |   |   |   |   |                     
-|customerlotOwner | String | VARCHAR2(45) |   |   |   |   |   |                       
-|carrierid | String | VARCHAR2(40) |   |   |   |   |   |                              
-|teChnology | String | VARCHAR2(40) |   |   |   |   |   |                             
-|forceReturnstepName | String | VARCHAR2(40) |   |   |   |   |   |                    
-|forceReturnStepSeq | String | VARCHAR2(40) |   |   |   |   |   |                     
-|synctotarget | String | VARCHAR2(10 |   |   |   |   |   |                            
-|mcSaction | String | VARCHAR2(40) |   |   |   |   |   |                              
-|fromFab | String | VARCHAR2(10) |   |   |   |   |   |                                
-|ToFab | String | VARCHAR2(10) |   |   |   |   |   |                                  
-|action | String | VARCHAR2(10) |   |   |   |   |   |                                 
-|ticketid | String | VARCHAR2(100) |   |   |   |   |   |                              
-|receivebackaction | String | VARCHAR2(10) |   |   |   |   |   |                      
-|holddept | String | VARCHAR2(20) |   |   |   |   |   |                               
-|holdSection | String | VARCHAR2(20) |   |   |   |   |   |                            
-|holdCode | String | VARCHAR2(20) |   |   |   |   |   |                               
-|holdcComment | String | VARCHAR2(255) | × | √ |   |   |   |                          
-|owningsite | String | VARCHAR2(40) |   |   |   |   |   |                             
-|autoReturn | String | CHAR(1) |   |   |   |   |   |                                  
FabPilothistory | sysId | String | VARCHAR2(45) | √ | × |   |   | uuid |               
-|extendedProperties | String | VARCHAR2(45) |   |   |   |   |   |                     
-|eqpType | String | VARCHAR2(40) | × | √ |   |   |   |                                
-|EgpName | String | VARCHAR2(40) |   |   |   |   |   |                                
-|ChamberName | String | VARCHAR2(40) |   |   |   |   |   |                            
-|headerName | String | VARCHAR2(40) |   |   |   |   |   |                             
-|pilotBatChId | String | VARCHAR2(40) |   |   |   |   |   |                           
-|pilotLotId | String | VARCHAR2(40) |   |   |   |   |   |                             
-|pilotLotSysId | String | VARCHAR2(45) |   |   |   |   |   |                          
-|parentLotid | String | VARCHAR2(40) |   |   |   |   |   |                            
-|parentLotSysId | String | VARCHAR2(45) |   |   |   |   |   |                         
-|pilotWaferCount | Integer | Number(132) | × | √ |   |   |   |                        
-|state | String | VARCHAR2(40) |   |   |   |   |   |                                  
-|userid | String | VARCHAR2(40) |   |   |   |   |   |                                 
-|timestamp | String | VARCHAR2(18 |   |   |   |   |   |                               
-|pilotResult | String | VARCHAR2(10 |   |   |   |   |   |                             
-|oococcur | String | CHAR(1) |   |   |   |   |   |                                    
-|oosoccur | String | CHAR(1) |   |   |   |   |   |                                    
-|pilotReworkCount | Integer | Number(132) | × | √ |   |   |   |                       
-|pilotRecipeid | String | VARCHAR2(255) |   |   |   |   |   |                         
-|currenttryCount | Integer | Number(132) | × | √ |   |   |   |                        
-|productId | String | VARCHAR2(51) |   |   |   |   |   |                              
-|planId | String | VARCHAR2(51) |   |   |   |   |   |                                 
-|stepId | String | VARCHAR2(51) |   |   |   |   |   |                                 
-|stepSeq | String | VARCHAR2(255) |   |   |   |   |   |                               
-|grasphistkey | String | VARCHAR2(255) |   |   |   |   |   |                          
-|pilotOrder | Integer | Number(132) | × | √ |   |   |   |                             
-|carrierid | String | VARCHAR2(40) |   |   |   |   |   |                              
-|site | String | VARCHAR2(40) |   |   |   |   |   |                                   
-|pilotComment | String | VARCHAR2(4000) | × | √ |   |   |   |                         
-|triggeringOwner | String | VARCHAR2(255) |   |   |   |   |   |                       
-|triggeringkey | String | VARCHAR2(255) |   |   |   |   |   |                         
-|pilotGroupResult | String | VARCHAR2(10) |   |   |   |   |   |                       
-|usedRecipeType | String | VARCHAR2(40) |   |   |   |   |   |                         
-|usedRecipeGroup | String | VARCHAR2(40) |   |   |   |   |   |                        
-|usedRecipe | String | VARCHAR2(255) |   |   |   |   |   |                            
-|usedPpid | String | VARCHAR2(255) |   |   |   |   |   |                              
-|usedDlayoutRecipe | String | VARCHAR2(40) |   |   |   |   |   |                      
-|usedRotateorder | Integer | Number(132) | × | √ |   |   |   |                        
-|minWaferCountForFurnace | Integer | Number(132) | × | √ |   |   |   |                
-|maxWaferCountForFurname | Integer | Number(132) | × | √ |   |   |   |                
-|contextGroup | String | VARCHAR2(40)00 |   |   |   |   |   |                         
-|ovLcontextGroup | String | VARCHAR2(40)00 |   |   |   |   |   |                      
-|cdcountextGroup | String | VARCHAR2(40)00 |   |   |   |   |   |                      
-|r2rPilotCoutextGroupkey | String | VARCHAR2(255) |   |   |   |   |   |               
-|autopilot | String | CHAR(1) | × | √ |   |   |   |                                   
-|pilotType | String | VARCHAR2(40) |   |   |   |   |   |                              
-|isBatChPilot | String | CHAR(1) |   |   |   |   |   |                                
-|isWholelotpilot | String | CHAR(1) |   |   |   |   |   |                             
-|isPhysicalSplit | String | CHAR(1) |   |   |   |   |   |                             
-|isLogicalSplit | String | CHAR(1) |   |   |   |   |   |                              
-|allowRunWithDiffPilotCond | String | CHAR(1) |   |   |   |   |   |                   
-|maxTryCount | Integer | Number(132) | × | √ |   |   |   |                            
-|autoPilotResultcheck | String | CHAR(1) | × | √ |   |   |   |                        
-|ismultiPathSubPlanPilot | String | CHAR(1) |   |   |   |   |   |                     
-|multiPathSubPlanId | String | VARCHAR2(51 |   |   |   |   |   |                      
-|multiPathSubPlanSysId | String | VARCHAR2(45) |   |   |   |   |   |                  
-|multiPathSubPlan'sstageName | String | VARCHAR2(255) |   |   |   |   |   |           
-|multiPathSubPlanPilotStepId | String | VARCHAR2(51) |   |   |   |   |   |            
-|multiPathSubPlanPilotStepSeq | String | VARCHAR2(255) |   |   |   |   |   |          
-|currentRiskRunLotCNT | Integer | Number(132) | × | √ |   |   |   |                   
-|riskRunLotList | String | VARCHAR2(255) |   |   |   |   |   |                        
-|riskRunEndStep | String | VARCHAR2(255) |   |   |   |   |   |                        
-|AllowstartRiskRun | String | VARCHAR2(10 |   |   |   |   |   |                       
-|ResetTargetCondition | String | VARCHAR2(128 |   |   |   |   |   |                   
-|forcePatenRunPilotEqp | String | VARCHAR2(10 |   |   |   |   |   |                   
-|LinkContextGroup | String | VARCHAR2(40)00 |   |   |   |   |   |                     
-|BondLotId | String | VARCHAR2(40)00 |   |   |   |   |   |                            
-|FabRcdStepInfo | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
-|measWaferList | String | VARCHAR(500) | × | √ |   |   |   |                          
-|recipeId | String | VARCHAR(255) | × | √ |   |   |   |                               
-|stepDesc | String | VARCHAR(255) | × | √ |   |   |   |                               
-|dedicationFlag | String | VARCHAR(255) | × | √ |   |   |   |                         
-|equipmentId | String | VARCHAR(40) | × | √ |   |   |   |                             
-|equipmentCapability | String | VARCHAR(40) | × | √ |   |   |   |                     
-|location | String | VARCHAR(40) | × | √ |   |   |   |                                
-|edcName | String | VARCHAR(40) | × | √ |   |   |   |                                 
-|batChWaferCntCriteria | String | VARCHAR(40) | × | √ |   |   |   |                   
-|stage | String | VARCHAR(40) | × | √ |   |   |   |                                   
-|loadPortPurge | String | VARCHAR(40) | × | √ |   |   |   |                           
-|refStepType | String | VARCHAR(40) | × | √ |   |   |   |                             
-|correspondingStepSequence | String | VARCHAR(40) | × | √ |   |   |   |               
-|runCardMode | String | VARCHAR(40) | × | √ |   |   |   |                             
-|Chamber | String | VARCHAR(40) | × | √ |   |   |   |                                 
-|stepNo | String | VARCHAR(10) | × | √ |   |   |   |                                  
-|cotaminationLevel | String | VARCHAR(10) | × | √ |   |   |   |                       
-|processLocation | String | VARCHAR(10) | × | √ |   |   |   |                         
-|isFlowSpc | String | VARCHAR(1) | × | √ |   |   |   |                                
-|reworkFlag | String | VARCHAR(45) | × | √ |   |   |   |                              
FabRcdStepSeqInfo | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |              
-|stepObjRef | String | VARCHAR(45) | × | √ |   |   |   |                              
-|stepId | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|stepSeq | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|rwkStrStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                           
-|rwkEndStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                           
-|rtnStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                              
-|rwkFinishAction | String | VARCHAR(45) | × | √ |   |   |   |                         
FabRcdWaferGroup_N2M | sequence | Integer | Number(132) | √ | × |   |   |   |          
-|fromId | String | VARCHAR(45) | √ | × |   |   |   |                                  
-|linkName | String | VARCHAR(45) | √ | × |   |   |   |                                
-|keyData | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|toId | String | VARCHAR(45) | × | √ |   |   |   |                                    
-|keyType | String | VARCHAR(45) | × | √ |   |   |   |                                 
FabRunCard_N2M | sequence | Integer | Number(132) | √ | × |   |   |   |                
-|fromId | String | VARCHAR(45) | √ | × |   |   |   |                                  
-|linkName | String | VARCHAR(45) | √ | × |   |   |   |                                
-|keyData | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|toId | String | VARCHAR(45) | × | √ |   |   |   |                                    
-|keyType | String | VARCHAR(45) | × | √ |   |   |   |                                 
FabRunCard | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                     
-|enterRcWaferList | String | VARCHAR(45) | × | √ |   |   |   |                        
-|holdBriefDesc | String | VARCHAR(45) | × | √ |   |   |   |                           
-|holdDetailDesc | String | VARCHAR(45) | × | √ |   |   |   |                          
-|futureHoldBriefDesc | String | VARCHAR(45) | × | √ |   |   |   |                     
-|futureHoldDetailDesc | String | VARCHAR(45) | × | √ |   |   |   |                    
-|finishedActionBriefDesc | String | VARCHAR(45) | × | √ |   |   |   |                 
-|finishedActionDetailDesc | String | VARCHAR(45) | × | √ |   |   |   |                
-|rwkDetailDesc | String | VARCHAR(45) | × | √ |   |   |   |                           
-|loopId | Integer | Number(132) | × | √ |   |   |   |                                 
-|fwTimeStamp | Integer | Number(132) | × | √ |   |   |   |                            
-|runCardId | String | VARCHAR(45) | × | √ |   |   |   |                               
-|rrcMode | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|srcType | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|status | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|userId | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|opMode | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|cotaminationLevel | String | VARCHAR(45) | × | √ |   |   |   |                       
-|futureHoldStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                       
-|finishedAction | String | VARCHAR(45) | × | √ |   |   |   |                          
-|rwkReasonCode | String | VARCHAR(45) | × | √ |   |   |   |                           
-|parentRcId | String | VARCHAR(45) | × | √ |   |   |   |                              
-|nestedNum | String | VARCHAR(45) | × | √ |   |   |   |                               
-|department | String | VARCHAR(45) | × | √ |   |   |   |                              
-|section | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|lastUpdateUser | String | VARCHAR(45) | × | √ |   |   |   |                          
-|path | String | VARCHAR(45) | × | √ |   |   |   |                                    
-|activity | String | VARCHAR(45) | × | √ |   |   |   |                                
-|destFoup | String | VARCHAR(45) | × | √ |   |   |   |                                
-|bsStatus | String | VARCHAR(45) | × | √ |   |   |   |                                
-|createDateTime | String | VARCHAR(45) | × | √ |   |   |   |                          
-|modifiedDateTime | String | VARCHAR(45) | × | √ |   |   |   |                        
-|category | String | VARCHAR(45) | × | √ |   |   |   |                                
-|splitCondition | String | VARCHAR(45) | × | √ |   |   |   |                          
-|splitType | String | VARCHAR(45) | × | √ |   |   |   |                               
FabRcdWaferGroup | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
-|waferGroup | String | VARCHAR(45) | × | √ |   |   |   |                              
-|planName | String | VARCHAR(45) | × | √ |   |   |   |                                
-|planRevision | String | VARCHAR(45) | × | √ |   |   |   |                            
-|startStepId | String | VARCHAR(45) | × | √ |   |   |   |                             
-|startStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                            
-|endStepId | String | VARCHAR(45) | × | √ |   |   |   |                               
-|endStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                              
-|assignedCarrierId | String | VARCHAR(45) | × | √ |   |   |   |                       
-|activity | String | VARCHAR(45) | × | √ |   |   |   |                                
-|path | String | VARCHAR(45) | × | √ |   |   |   |                                    
-|waferGroupNo | String | VARCHAR(45) | × | √ |   |   |   |                            
FabRcdLotList | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                  
-|waferQty | Integer | Number(132) | × | √ |   |   |   |                               
-|waferGroupRef | String | VARCHAR(45) | × | √ |   |   |   |                           
-|lotId | String | VARCHAR(40) | × | √ |   |   |   |                                   
-|carrierId | String | VARCHAR(45) | × | √ |   |   |   |                               
-|rcExcPlanName | String | VARCHAR(45) | × | √ |   |   |   |                           
-|rcExcPlanRevision | String | VARCHAR(45) | × | √ |   |   |   |                       
-|rcExcStepId | String | VARCHAR(45) | × | √ |   |   |   |                             
-|rcExcStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                            
-|returnStepId | String | VARCHAR(45) | × | √ |   |   |   |                            
-|returnStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                           
-|mergeStepId | String | VARCHAR(45) | × | √ |   |   |   |                             
-|mergeStepSeq | String | VARCHAR(45) | × | √ |   |   |   |                            
-|parentLotId | String | VARCHAR(45) | × | √ |   |   |   |                             
-|effectiveTime | String | VARCHAR(45) | × | √ |   |   |   |                           
-|isCompleted | String | VARCHAR(45) | × | √ |   |   |   |                             
RtdBulletLotReservation | step_Uid | String | VARCHAR(45) | √ | × |   |   |   |        
-|ppId | String | VARCHAR(45) | × | × |   |   |   |                                    
-|lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|availablePpIds | String | VARCHAR(45) | × | √ |   |   |   |                          
-|availableStnList | String | VARCHAR(45) | × | √ |   |   |   |                        
-|remark | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|modifyComment | String | VARCHAR(45) | × | √ |   |   |   |                           
-|modifyUsr | String | VARCHAR(45) | × | √ |   |   |   |                               
-|modifyPpId | String | VARCHAR(45) | × | √ |   |   |   |                              
-|stepName | String | VARCHAR(45) | × | √ |   |   |   |                                
-|eqpName | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|recipe | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|estTime | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|rsvType | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|rsvUnit | String | VARCHAR(45) | × | √ |   |   |   |                                 
-|create | String | VARCHAR(45) | × | √ |   |   |   |                                  
-|modifyTime | String | VARCHAR(45) | × | √ |   |   |   |                              
-|modifyEqpName | String | VARCHAR(45) | × | √ |   |   |   |                           
-|modifyRecipe | String | VARCHAR(45) | × | √ |   |   |   |                            
-|modifyEstTime | String | VARCHAR(45) | × | √ |   |   |   |                           
-|modifyRsvType | String | VARCHAR(45) | × | √ |   |   |   |                           
-|modifyRsvUnit | String | VARCHAR(45) | × | √ |   |   |   |                           
-|reticleId | String | VARCHAR(45) | × | √ |   |   |   |                               
-|lotSpeed | String | VARCHAR(45) | × | √ |   |   |   |                                
-|lotPriority | String | VARCHAR(45) | × | √ |   |   |   |                             
-|pTime | String | VARCHAR(45) | × | √ |   |   |   |                                   
-|stepCycleTime | String | VARCHAR(45) | × | √ |   |   |   |                           
FabRcpRecipe | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                   
-|parameters | String | VARCHAR(512) | × | √ |   | × |   |                             
-|recipeId | String | VARCHAR(255) | × | √ |   |   |   |                               
-|ppId | String | VARCHAR(255) | × | √ |   |   |   |                                   
-|description | String | VARCHAR2(255) | × | √ |   |   |   |                           
-|rmsRecipe | String | VARCHAR2(255) | × | √ |   | × |   |                             
-|stateComment | String | VARCHAR2(255) | × | √ |   | × |   |                          
-|holdReleaseComment | String | VARCHAR2(255) | × | √ |   | × |   |                    
-|batChStateChangeComment | String | VARCHAR2(255) | × | √ |   | × |   |               
-|accumulatedHoldCount | Integer | Number(132) | × | √ |   |   | O |                   
-|holdCount | Integer | Number(132) | × | √ |   |   | O |                              
-|fwTimeStamp | Integer | Number(132) | × | √ |   |   | O |                            
-|extendedProperties | String | VARCHAR(45) | × | √ |   | × |   |                      
-|extendedRecipeRef | String | VARCHAR(45) | × | √ |   |   | uuid |                    
-|currentHistory | String | VARCHAR(45) | × | √ |   |   | uuid |                       
-|recipeType | String | VARCHAR(40) | × | √ |   |   | serid |                          
-|equipmentType | String | VARCHAR(40) | × | √ |   |   |   |                           
-|equipmentName | String | VARCHAR(40) | × | √ |   |   |   |                           
-|priority | String | VARCHAR(40) | × | √ |   | × |   |                                
-|currentState | String | VARCHAR(40) | × | √ |   |   | Enable |                       
-|runTimeState | String | VARCHAR(40) | × | √ |   |   |   |                            
-|validPeriod | String | VARCHAR(40) | × | √ |   | × |   |                             
-|periodType | String | VARCHAR(40) | × | √ |   | × |   |                              
-|lastUpdateUser | String | VARCHAR(40) | × | √ |   |   |   | Exam                     
-|idletimeduration | String | VARCHAR(40) | × | √ |   | × |   |                        
-|lastProcEndTime | String | VARCHAR(40) | × | √ |   | × |   |                         
-|rIrLevel | String | VARCHAR(40) | × | √ |   | × |   |                                
-|modifiedDateTime | Instant | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS      
-|isPilot | String | CHAR(1) | × | √ |   |   |   |                                     
-|historyIsSuppressed | String | CHAR(1) | × | √ |   |   | F |                         
-|historyHasBeenSuppressed | String | CHAR(1) | × | √ |   |   | F |                    
-|disablebyunavailableeqp | String | CHAR(1) | × | √ |   |   | D |                     
FabRcpRecipe_N2M | sequence | Integer | Number(132) | √ | × |   |   |   |              
-|fromId | String | VARCHAR(45) | √ | × |   |   | uuid |                               
-|linkName | String | VARCHAR(20) | √ | × |   |   |   |                                
-|keyData | String | VARCHAR(255) | × | √ |   |   |   |                                
-|toId | String | VARCHAR(45) | × | √ |   |   |   |                                    
-|keyType | String | CHAR(4) | × | √ |   |   |   |                                     
FabRcpRecipeVARCHAR2(ChamberFlow | sysId | String | VARCHAR(45) | √ | × |   |   | uuid 
-|ChamberIds | String | VARCHAR(512) | × | √ |   |   |   | 10位                         
-|headerIds | String | VARCHAR(512) | × | √ |   | × |   |                              
-|extendedProperties | String | VARCHAR(45) | × | √ |   | × |   |                      
-|currentHistory | String | VARCHAR(45) | × | √ |   |   | uuid |                       
-|ChamberFlow | String | VARCHAR(40) | × | √ |   |   | B/A |                           
-|headerFlow | String | VARCHAR(40) | × | √ |   | × |   |                              
-|historyIsSuppressed | String | CHAR(1) | × | √ |   |   | F |                         
-|historyHasBeenSuppressed | String | CHAR(1) | × | √ |   |   | F |                    
FabRunInfo | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                     
-|stepSeq | String | VARCHAR(255) | × | √ |   |   |   | xxx.1.xxx                      
-|stage | String | VARCHAR(255) | × | √ |   |   |   |                                  
-|recipe | String | VARCHAR(255) | × | √ |   |   |   |                                 
-|ppId | String | VARCHAR(255) | × | √ |   |   |   |                                   
-|reticleId | String | VARCHAR(255) | × | √ |   | × |   |                              
-|teChnology | String | VARCHAR(255) | × | √ |   | × |   |                             
-|adhocPlanDepth | Integer | Number(132) | × | √ |   |   | 0 |                         
-|qty | Integer | Number(132) | × | √ |   |   | 25 |                                   
-|priority | Integer | Number(132) | × | √ |   |   | 5 |                               
-|processedWaferCnt | Integer | Number(132) | × | √ |   |   | 0 |                      
-|remindingWaferCnt | Integer | Number(132) | × | √ |   |   | 0 |                      
-|cjId | String | VARCHAR2(60) | × | √ |   |   |   | xxx_xxx_xxx                       
-|pjId | String | VARCHAR2(60) | × | √ |   |   |   |                                   
-|productId | String | VARCHAR2(51) | × | √ |   |   |   |                              
-|topplanId | String | VARCHAR2(51) | × | √ |   |   |   |                              
-|subplanId | String | VARCHAR2(51) | × | √ |   |   |   |                              
-|stepId | String | VARCHAR2(51) | × | √ |   |   |   |                                 
-|adhocPlanId | String | VARCHAR2(51) | × | √ |   |   |   |                            
-|jobintxnId | String | VARCHAR2(45) | × | √ |   |   | uuid |                          
-|jobOutTxnId | String | VARCHAR2(45) | × | √ |   | × |   |                            
-|siteId | String | VARCHAR2(40) | × | √ |   |   | A |                                 
-|eqpId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|lotId | String | VARCHAR2(40) | × | √ |   |   |   |                                  
-|batchId | String | VARCHAR2(40) | × | √ |   |   |   | xxx_xxx_xxx                    
-|carrierId | String | VARCHAR2(40) | × | √ |   |   |   |                              
-|eqpType | String | VARCHAR2(40) | × | √ |   |   |   |                                
-|lotType | String | VARCHAR2(40) | × | √ |   |   | F1 |                               
-|jobintxnTime | Instant | VARCHAR2(40) | × | √ |   |   | F1 | DD/MM/YYYY HH:MM:SS     
-|jobOutTxnTime | Instant | VARCHAR2(40) | × | √ |   | × |   | DD/MM/YYYY HH:MM:SS     
-|processType | String | VARCHAR2(40) | × | √ |   |   | Lot | DD/MM/YYYY HH:MM:SS      
-|processStartTimestamp | String | VARCHAR2(40) | × | √ |   |   | Lot | DD/MM/YYYY HH:M
-|processEndTimestamp | String | VARCHAR2(40) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS
-|materialtype | String | VARCHAR2(40) | × | √ |   | × |   |                           
-|seasontype | String | VARCHAR2(40) | × | √ |   | × |   |                             
-|isCancelled | String | CHAR(1) | × | √ |   |   | F |                                 
-|fromJobOut | String | CHAR(1) | × | √ |   |   | F |                                  
  |   |   |   |   |   |   |   |   |                                                    
FwProductVersion | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
 -| description | String | VARCHAR2(255) | × | √ |   | × |   |                         
 -| id | Integer | Number(132) | × | √ |   | 0 |   |                                   
 -| subUnitCount | Integer | Number(132) | × | √ |   | 0 |   |                         
 -| partitionId | Integer | Number(132) | × | √ |   | 0 |   |                          
 -| lastHistory | String | VARCHAR(45) | × | √ |   |   | uuid |                        
 -| extendedProperties | String | VARCHAR(45) | × | √ |   | × |   |                    
 -| owner | String | VARCHAR(40) | × | √ |   |   |   |                                 
 -| revstate | String | VARCHAR(40) | × | √ |   |   | Frozen |                         
 -| productName | String | VARCHAR(40) | × | √ |   |   |   |                           
 -| productFamily | String | VARCHAR(40) | × | √ |   | × |   |                         
 -| primaryPlan | String | VARCHAR(40) | × | √ |   |   |   |                           
 -| code | String | VARCHAR(40) | × | √ |   | × |   |                                  
 -| model | String | VARCHAR(40) | × | √ |   | × |   |                                 
 -| type | String | VARCHAR(40) | × | √ |   | × |   |                                  
 -| tagStr | String | VARCHAR(40) | × | √ |   | × |   |                                
 -| revision | String | CHAR(10) | × | √ |   |   | O |                                 
 -| validated | Boolean | CHAR(1) | × | √ |   |   | F |                                
 -| hasSubProducts | String | CHAR(1) | × | √ |   |   | F |                            
 -|   |   |   |   |   |   |   |   |                                                    
FwProductVersion_N2M | sequence | Integer | Number(132) | √ | × |   |   |   |          
 -| fromId | String | VARCHAR(45) | √ | × |   |   | uuid |                             
 -| linkName | String | VARCHAR(20) | √ | × |   |   |   |                              
 -| keyData | String | VARCHAR(255) | × | √ |   |   | MWEFE-OXER |                     
 -| toId | String | VARCHAR(45) | × | √ |   |   | uuid |                               
 -| keyType | String | CHAR(4) | × | √ |   |   |   |                                   
 -| processPlan | Entity |   | × | √ | FwProcessPlan(sysId) |   | uuid |               
 -| productVersion | Entity |   | × | √ | FwProductVersion(sysId) |   | uuid |         
 -|   |   |   |   |   |   |   |   |                                                    
FwProduct | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                      
 -| activeVersion | Integer | Number(132) | × | √ |   |   | 1 |                        
 -| nextVersion | Integer | Number(132) | × | √ |   |   | 2 |                          
 -| partitionId | Integer | Number(132) | × | √ |   |   | 0 |                          
 -| fwTimeStamp | Integer | Number(132) | × | √ |   |   | 4 |                          
 -| extendedProperties | String | VARCHAR(45) | × | √ |   |   | uuid |                 
 -| name | String | VARCHAR(45) | × | √ |   |   |   |                                  
 -|   |   |   |   |   |   |   |   |                                                    
FwProduct_N2M | sequence | Integer | Number(132) | √ | × |   |   |   |                 
  | fromId | String | VARCHAR(45) | √ | × |   |   |   |                                
  | linkName | String | VARCHAR(255) | √ | × |   |   |   |                             
  | keyData | String |   | × | √ |   |   | 0 |                                         
  | toId | String |   | × | √ |   |   | uuid |                                         
  | keyType | String |   | × | √ |   |   | S4 |                                        
  | productVersion | Entity | VARCHAR2(45) | × | √ | FwProductVersion(sysId) |   | uuid
  | product | Entity | VARCHAR2(45) | × | √ | FwProduct(sysId) |   | uuid |            
  |   |   |   |   |   |   |   |   |                                                    
13.FabLotCarrierExt | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |            
  | teChnology | String | VARCHAR2(4000) | × | √ |   |   |   |                         
  | ownerInfo | String | VARCHAR(255) | × | √ |   |   |   |                            
  | ppId | String | VARCHAR(255) | × | √ |   | × |   |                                 
  | randomsequence | String | VARCHAR(255) | × | √ |   | × |   |                       
  | lastLendDepartment | String | VARCHAR(255) | × | √ |   | × |   |                   
  | lastLendReasonCode | String | VARCHAR(255) | × | √ |   | × |   |                   
  | lastLendSection | String | VARCHAR(255) | × | √ |   | × |   |                      
  | carrierPriority | Integer | Number(132) | × | √ |   |   | 0 |                      
  | currentCleaningCount | Integer | Number(132) | × | √ |   |   | 0 |                 
  | loadingSequence | Integer | Number(132) | × | √ |   |   | 0 |                      
  | totalUsedCount | Integer | Number(132) | × | √ |   |   |   |                       
  | usedCount | Integer | Number(132) | × | √ |   |   |   |                            
  | recycleCount | Integer | Number(132) | × | √ |   |   | 0 |                         
  | unloadingSequence | Integer | Number(132) | × | √ |   |   | 0 |                    
  | lotRef | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | assetNo | String | VARCHAR(40) | × | √ |   |   |   |                               
  | batchId | String | VARCHAR2(40) | × | √ |   |   |   | xxx_xxx_xxx                  
  | batChType | String | VARCHAR2(40) | × | √ |   | × |   |                            
  | carrierCategory | String | VARCHAR2(40) | × | √ |   |   | Engineer |               
  | carrierKind | String | VARCHAR2(40) | × | √ |   |   | FOSB |                       
  | carrierModelNumber | String | VARCHAR2(40) | × | √ |   |   | 300E |                
  | carrierType | String | VARCHAR2(40) | × | √ |   |   | FE |                         
  | TypeUpdateTime | String | VARCHAR(40) | × | √ |   | × |   |                        
  | carrierVendor | String | VARCHAR(40) | × | √ |   |   |   |                         
  | cleanControlFlag | String | VARCHAR(40) | × | √ |   | × |   |                      
  | createMode | String | VARCHAR(40) | × | √ |   |   | AUTO |                         
  | fosbFlab | String | VARCHAR(40) | × | √ |   |   | N |                              
  | mainLotId | String | VARCHAR(40) | × | √ |   |   |   |                             
  | ownerUser | String | VARCHAR(40) | × | √ |   | × |   |                             
  | preFoupType | String | VARCHAR(40) | × | √ |   |   | FE |                          
  | processStartType | String | VARCHAR(40) | × | √ |   | × |   |                      
  | rfidStatus | String | VARCHAR(40) | × | √ |   |   | Normal |                       
  | stampId | String | VARCHAR(40) | × | √ |   |   |   |                               
  | state | String | VARCHAR(40) | × | √ |   |   | TnUse |                             
  | tagId | String | VARCHAR(40) | × | √ |   | × |   |                                 
  | typeOfBatCh | String | VARCHAR(40) | × | √ |   | × |   |                           
  | vendorSerialNumber | String | VARCHAR(40) | × | √ |   |   | test |                 
  | inspectionflowname | String | VARCHAR(40) | × | √ |   | × |   |                    
  | inspectionname | String | VARCHAR(40) | × | √ |   | × |   |                        
  | nitrogenstomata | String | VARCHAR(40) | × | √ |   |   | T |                       
  | lastCleaningEqp | String | VARCHAR(40) | × | √ |   | × |   |                       
  | isCleanMonitor | String | VARCHAR(40) | × | √ |   | × |   |                        
  | lastInspectionResult | String | VARCHAR(40) | × | √ |   | × |   |                  
  | categoryUpdatedTime | String | VARCHAR(40) | × | √ |   | × |   |                   
  | inspectionFlowVersion | String | VARCHAR(40) | × | √ |   | × |   |                 
  | inspectionStepSeq | String | VARCHAR(40) | × | √ |   | × |   |                     
  | createTime | Integer | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS          
  | lastAssignTime | Integer | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS      
  | lastCleaningTime | Integer | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS    
  | lastLocationTime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx      
  | laStreleaseTime | Integer | CHAR(18) | × | √ |   | × |   | DD/MM/YYYY HH:MM:SS     
  | laStrepairTime | String | CHAR(18) | × | √ |   | × |   | yyyyMMDD xxxxxxxxx        
  | lastStateTime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx         
  | lastdowngradetime | String | CHAR(18) | × | √ |   | × | × |                        
  | lastinspectiontime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx    
  | hoq | String | CHAR(1) | × | √ |   | × |   |                                       
  | isCarrierOut | String | CHAR(1) | × | √ |   | × |   |                              
  | isLended | String | CHAR(1) | × | √ |   | × |   |                                  
  |   |   |   |   |   |   |   |   |                                                    
12.FabProcessPlanExt | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |           
  | maxReworkCount | Integer | Number(132) | × | √ |   |   | 0 |                       
  | parent | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | monitorType | String | VARCHAR(40) | × | √ |   | × |   |                           
  | planGroup | String | VARCHAR(40) | × | √ |   | × |   |                             
  | planType | String | VARCHAR(40) | × | √ |   |   | normal |                         
  | teChnologyId | String | VARCHAR(40) | × | √ |   | × |   |                          
  | versionDateTime | Integer | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS     
  | isLoopFlow | String | CHAR(1) | × | √ |   | × |   |                                
  |   |   |   |   |   |   |   |   |                                                    
FwProcessPlan | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                  
  | activeVersion | Integer | Number(132) | × | √ |   |   |   |                        
  | nextVersion | Integer | Number(132) | × | √ |   |   |   |                          
  | partitionId | Integer | Number(132) | × | √ |   |   | 0 |                          
  | fwTimeStamp | Integer | Number(132) | × | √ |   |   |   |                          
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   | uuid |                 
  | name | String | VARCHAR(40) | × | √ |   |   |   |                                  
  |   |   |   |   |   |   |   |   |                                                    
11.FwHoldRelease | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
  | briefDescription | String | VARCHAR2(4000) | × | √ |   |   |   |                   
  | detailDescription | String | VARCHAR2(4000) | × | √ |   |   |   |                  
  | reason | String | VARCHAR2(255) | × | √ |   |   |   |                              
  | reasonDescription | String | VARCHAR2(255) | × | √ |   |   |   |                   
  | holdSysId | String | VARCHAR2(45) | × | √ |   |   | uuid |                         
  | userId | String | VARCHAR2(45) | × | √ |   |   | CAP |                             
  | restoreToState | String | VARCHAR2(40) | × | √ |   |   | Active |                  
  | commentCode | String | VARCHAR2(40) | × | √ |   |   | Hntlot |                     
  | holdId | String | VARCHAR2(40) | × | √ |   | × |   |                               
  | holdType | String | VARCHAR2(40) | × | √ |   |   | normal |                        
  | holdTime | Instant | CHAR(18) | × | √ |   |   |   | DD/MM/SS HH:MM:SS              
  | modifiedDateTime | Instant | CHAR(18) | × | √ |   |   |   |                        
  |   |   |   |   |   |   |   |   |                                                    
10.FabWipStepExt | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
  | trackingInfo | String | VARCHAR2(4000) | × | √ |   | × |   |                       
  | next1Recipe | String | VARCHAR2(255) | × | √ |   |   |   |                         
  | next1StepDecription | String | VARCHAR2(255) | × | √ |   |   |   |                 
  | next2Recipe | String | VARCHAR2(255) | × | √ |   |   |   |                         
  | next2StepDescription | String | VARCHAR2(255) | × | √ |   |   |   |                
  | prevStepPartProgId | String | VARCHAR2(255) | × | √ |   |   |   |                  
  | prevStepRecipeName | String | VARCHAR2(255) | × | √ |   |   |   |                  
  | prevStepSeq | String | VARCHAR2(255) | × | √ |   |   |   | xxx.1.xxx               
  | parent | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | next1StepId | String | VARCHAR(45) | × | √ |   |   |   |                           
  | next1StepSeq | String | VARCHAR(45) | × | √ |   |   |   | xxx.1.xxx                
  | next2StepId | String | VARCHAR(45) | × | √ |   |   |   |                           
  | next2StepSeq | String | VARCHAR(45) | × | √ |   |   |   | xxx.1.xxx                
  | dispatChedUser | String | VARCHAR(40) | × | √ |   |   | AMZ |                      
  | lastTrackOutUser | String | VARCHAR(40) | × | √ |   |   | AMA |                    
  | next1ResourceType | String | VARCHAR(40) | × | √ |   |   | Dummy |                 
  | next2ResourceType | String | VARCHAR(40) | × | √ |   |   |   |                     
  | prevStepEqpId | String | VARCHAR(40) | × | √ |   |   |   |                         
  | prevStepId | String | VARCHAR(40) | × | √ |   |   |   |                            
  | stepObjective | String | VARCHAR(40) | × | √ |   | × |   |                         
  | trackingGroup | String | VARCHAR(40) | × | √ |   |   |   |                         
  | dispatChedTime | Instant | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS      
  | lastTrackingOutTime | Instant | CHAR(18) | × | √ |   |   |   |                     
  | next1ReourceKing | String | CHAR(1) | × | √ |   |   | T |                          
  | next2ResourceKind | String | CHAR(1) | × | √ |   |   | T |                         
  | preStepDecription | String | VARCHAR(40) |   |   |   | × |   |                     
  |   |   |   |   |   |   |   |   |                                                    
FabEqpCapability | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
  | parent | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | currentHistory | String | VARCHAR(45) | × | √ |   |   | uuid |                     
  | capabilityName | String | VARCHAR(40) | × | √ |   |   |   |                        
  | engUser | String | VARCHAR(40) | × | √ |   |   |   |                               
  | ptUser | String | VARCHAR(40) | × | √ |   |   |   |                                
  | lastugDateUser | String | VARCHAR(40) | × | √ |   |   |   |                        
  | modifiedDateTime | String | CHAR(18) | × | √ |   | × |   |                         
  | isEngEnable | String | CHAR(1) | × | √ |   |   | T |                               
  | isPtEnable | String | CHAR(1) | × | √ |   |   | F |                                
  | ignoreDoubleRun | String | CHAR(1) | × | √ |   |   | F |                           
  | historyIsSuppressed | String | CHAR(1) | × | √ |   |   | F |                       
  | historyHasBeenSuppressed | String | CHAR(1) | × | √ |   |   | F |                  
  |   |   |   |   |   |   |   |   |                                                    
FabEqpCurrentStateExt | sysId | String | VARCHAR(45) | √ | × |   | × | uuid |          
  | ocapIncidentId | String | VARCHAR2(2000) | × | √ |   |   |   |                     
  | currentLots | String | VARCHAR2(2000) | × | √ |   | × |   |                        
  | dummyLots | String | VARCHAR2(2000) | × | √ |   | × |   |                          
  | loadedFoup | String | VARCHAR2(2000) | × | √ |   | × |   |                         
  | reservedFoup | String | VARCHAR2(2000) | × | √ |   | × |   |                       
  | runningLots | String | VARCHAR2(2000) | × | √ |   | × |   |                        
  | errorReason | String | VARCHAR(255) | × | √ |   |   |   |                          
  | ppId | String | VARCHAR(255) | × | √ |   |   |   |                                 
  | recipId | String | VARCHAR(255) | × | √ |   | × |   |                              
  | reticleId | String | VARCHAR(255) | × | √ |   |   |   |                            
  | laStrecipeid | String | VARCHAR(255) | × | √ |   |   |   |                         
  | lastseasonId | String | VARCHAR(255) | × | √ |   |   |   |                         
  | secondlaStrecipeid | String | VARCHAR(255) | × | √ |   |   |   |                   
  | avaliableDummyCapacity | Integer | Number(132) | × | √ |   |   |   |               
  | avaliableCapacity | Integer | Number(132) | × | √ |   |   |   |                    
  | ChamberRunCount | Integer | Number(132) | × | √ |   |   |   |                      
  | disabledCapacity | Integer | Number(132) | × | √ |   |   |   |                     
  | numOfOngoingPilet | Integer | Number(132) | × | √ |   |   |   |                    
  | rotateOrder | Integer | Number(132) | × | √ |   |   |   |                          
  | usedCapacity | Integer | Number(132) | × | √ |   |   | uuid |                      
  | parent | String | VARCHAR(45) | × | √ |   |   |   |                                
  | autoMode | String | VARCHAR(45) | × | √ |   | × |   |                              
  | sharedEqpSynsStatus | String | VARCHAR(45) | × | √ |   | × |   |                   
  | dispatChingMode | String | VARCHAR(40) | × | √ |   |   |   |                       
  | eqpMode | String | VARCHAR(40) | × | √ |   | × |   |                               
  | eqpSequence | String | VARCHAR2(40) | × | √ |   |   | RUN |                        
  | eqpStateGroup | String | VARCHAR2(40) | × | √ |   | × |   |                        
  | failureCode1 | String | VARCHAR2(40) | × | √ |   | × |   |                         
  | failureCode2 | String | VARCHAR2(40) | × | √ |   | × |   |                         
  | furPreviousBatChId | String | VARCHAR2(40) | × | √ |   | × |   |                   
  | furPreviousLot | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | layoutRecipeId | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | maxWaferCount | String | VARCHAR2(40) | × | √ |   | × |   |                        
  | minWaferCount | String | VARCHAR2(40) | × | √ |   | × |   |                        
  | padLifeTime | String | VARCHAR2(40) | × | √ |   | × |   |                          
  | padNo | String | VARCHAR2(40) | × | √ |   |   |   |                                
  | product | String | VARCHAR2(40) | × | √ |   |   |   |                              
  | recipeType | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | pmCompleteTime | Instante | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS     
  | lastCycleTime | Instante | CHAR(18) | × | √ |   | × |   |                          
  | reservedTime | Instante | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx        
  | lastjobintime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx         
  | lastProcessendtime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx    
  | lastprocessstarttime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx  
  | lastseasonidcompletedtime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxx
  | secondlastjobintime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx   
  | secondlastprocessendtime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxx
  | secondlastprocessstarttime | String | CHAR(13) | × | √ |   |   |   | yyyyMMDD xxxxx
  | erLowerSpec | String | CHAR(13) | × | √ |   | × |   |                              
  | erSpec | String | CHAR(13) | × | √ |   | × |   |                                   
  | erUpperSped | String | CHAR(13) | × | √ |   | × |   |                              
  | currentErValue | String | CHAR(13) | × | √ |   | × |   |                           
  | queueDrainUpValue | String | CHAR(13) | × | √ |   | × |   |                        
  | isMonitorRequired | String | CHAR(13) | × | √ |   | × |   |                        
  | queueErValue | String | CHAR(13) | × | √ |   | × |   |                             
  | queueDrainLevel | String | CHAR(10) | × | √ |   |   | F |                          
  | isMonitorOngoing | String | CHAR(1) | × | √ |   |   | F |                          
  | isMonitorRequired | String | CHAR(1) | × | √ |   |   | F |                         
  | isPilotOngoing | String | CHAR(1) | × | √ |   |   | F |                            
  | isPilotRequired | String | CHAR(1) | × | √ |   |   | F |                           
  | isReserved | String | CHAR(1) | × | √ |   |   | F |                                
  | isSeasonOngoing | String | CHAR(1) | × | √ |   |   | F |                           
  | isSeasonRequired | String | CHAR(1) | × | √ |   |   | F |                          
  | pmDue | String | CHAR(1) | × | √ |   |   | F |                                     
  | stgDispatChFurnaceBatCh | String | CHAR(1) | × | √ |   |   | F |                   
  | intoolrecoveryprocessing | String | CHAR(1) | × | √ |   |   | F |                  
  | pausetoolrecoveryprocess | String | CHAR(1) | × | √ |   |   | F |                  
  | pdeflag | String | CHAR(1) | × | √ |   |   | F |                                   
  | surflag | String | CHAR(1) | × | √ |   |   | F |                                   
  |   |   |   |   |   |   |   |   |                                                    
FabEqpEquipmentCaExt | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |           
  | measureEqpType | String | VARCHAR2(255) | × | √ |   | × |   |                      
  | parent | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | dept | String | VARCHAR(40) | × | √ |   |   | LTTHO |                              
  | ee | String | VARCHAR(40) | × | √ |   |   | LTTHO |                                
  | fablayoutArea | String | VARCHAR(40) | × | √ |   |   | B15 |                       
  | mfgArea | String | VARCHAR(40) | × | √ |   |   | PDP1X |                           
  | mfgEquipmentGroup | String | VARCHAR(40) | × | √ |   | × |   |                     
  | matChFunction | String | VARCHAR(40) | × | √ |   | × |   |                         
  | moduleArea | String | VARCHAR(40) | × | √ |   |   | LITHO |                        
  | pe | String | VARCHAR(40) | × | √ |   |   | LITHO |                                
  | peDept | String | VARCHAR(40) | × | √ |   |   |   |                                
  | peSection | String | VARCHAR(40) | × | √ |   |   |   |                             
  | peTel | String | VARCHAR(40) | × | √ |   |   |   |                                 
  | rrcArea | String | VARCHAR(40) | × | √ |   |   |   |                               
  | rrcEqpType | String | VARCHAR2(40) | × | √ |   |   |   |                           
  | rrcWorhflow | String | VARCHAR2(40) | × | √ |   |   |   |                          
  | section | String | VARCHAR2(40) | × | √ |   |   |   |                              
  | storCherType | String | VARCHAR2(40) | × | √ |   |   |   |                         
  | tel | String | VARCHAR2(40) | × | √ |   |   |   |                                  
  | auxMode | String | CHAR(1) | × | √ |   |   | T |                                   
  | mToulChamberFlag | String | CHAR(1) | × | √ |   |   | F |                          
  | mulChamber | String | CHAR(1) | × | √ |   |   | F |                                
  | pdeFlag | String | CHAR(1) | × | √ |   |   | F |                                   
  | randomFlag | String | CHAR(1) | × | √ |   |   | F |                                
  | triggerRecoverFlag | String | CHAR(1) | × | √ |   |   | F |                        
  | waferSelediousOnly | String | CHAR(1) | × | √ |   |   | F |                        
  |   |   |   |   |   |   |   |   |                                                    
FabEqpSeasonProcess | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |            
  | cordrdId | String | VARCHAR(255) | × | √ |   |   |   |                             
  | slotPosition | String | VARCHAR(255) | × | √ |   | × |   |                         
  | seasonRecipe | String | VARCHAR(255) | × | √ |   |   |   |                         
  | seasonPpid | String | VARCHAR(255) | × | √ |   |   |   |                           
  | sequence | Integer | Number(132) | √ | × |   |   |   |                             
  | repeat | Integer | Number(132) | × | √ |   |   |   |                               
  | waferoty | Integer | Number(132) | × | √ |   |   |   |                             
  | repeatCount | Integer | Number(132) | × | √ |   |   |   |                          
  | processedSeasonCount | Integer | Number(132) | × | √ |   |   |   |                 
  | eqpName | String | VARCHAR(40) | × | √ |   |   |   |                               
  | ChamberName | String | VARCHAR(40) | × | √ |   |   |   |                           
  | headerName | String | VARCHAR(40) | × | √ |   |   |   |                            
  | controlType | String | VARCHAR(40) | × | √ |   |   |   |                           
  | lotId | String | VARCHAR2(40) | × | √ |   |   | season |                           
  | state | String | VARCHAR2(40) | × | √ |   |   |   |                                
  | groupId | String | VARCHAR2(40) | × | √ |   |   |   |                              
  | finish | String | VARCHAR2(40) | × | √ |   | × |   |                               
  | product | String | VARCHAR2(40) | × | √ |   |   |   |                              
  | processPlan | String | VARCHAR2(40) | × | √ |   |   |   |                          
  | reuseOnlyForSame | String | VARCHAR2(40) | × | √ |   |   |   |                     
  | mergeOnlyToSame | String | VARCHAR2(40) | × | √ |   |   |   |                      
  | completeType | String | VARCHAR2(40) | × | √ |   |   |   |                         
  | contaminationLevel | String | VARCHAR2(40) | × | √ |   |   |   |                   
  | modifiedDateTime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx      
  | conSupportStandalone | String | CHAR(1) | × | √ |   |   | T |                      
  | multiLotInFoup | String | CHAR(1) | × | √ |   |   | T |                            
  | oneBatchOnlyInFoup | String | CHAR(1) | × | √ |   |   | T |                        
  | reuseConstraint | String | CHAR(1) | × | √ |   |   | T |                           
  | mergeConstraint | String | CHAR(1) | × | √ |   |   | F |                           
  | mergeToSameCount | String | CHAR(1) | × | √ |   |   | F |                          
  | nonWaferSeason | String | CHAR(1) | × | √ |   |   | F |                            
  | isParallel | String | CHAR(1) | × | √ |   |   | F |                                
  | isSerial | String | CHAR(1) |   |   |   |   | F |                                  
  |   |   |   |   |   |   |   |   |                                                    
FabEqpStateExt | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                 
  | color | String | VARCHAR(255) | × | √ |   |   | 18 |                               
  | parent | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | eloState | String | VARCHAR(40) | × | √ |   |   |   |                              
  | eloStateDetailed | String | VARCHAR(40) | × | √ |   | × |   |                      
  | es8State | String | VARCHAR(40) | × | √ |   | × |   |                              
  | sr | String | VARCHAR(40) | × | √ |   | × |   |                                    
  | eqpStateClass | String | VARCHAR(40) | × | √ |   | × |   |                         
  | eqpStateGroup | String | VARCHAR(40) | × | √ |   |   | PM |                        
  | upOrDown | String | VARCHAR(40) | × | √ |   |   | up |                             
  |   |   |   |   |   |   |   |   |                                                    
FabLotExt | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                      
  | mixRunUpdateInfo | String | VARCHAR2(1024) | × | √ |   | × |   |                   
  | ChamberIds | String | VARCHAR(512) | × | √ |   | × |   |                           
  | lastStageInfo | String | VARCHAR(512) | × | √ |   | × |   |                        
  | ppIdParan | String | VARCHAR(512) | × | √ |   | × |   |                            
  | carSpecialActions | String | VARCHAR(512) | × | √ |   | × |   |                    
  | wsttpinformation | String | VARCHAR2(2000) | × | √ |   | × |   |                   
  | wstFromInfo | String | VARCHAR(512) | × | √ |   | × |   |                          
  | aliasCurrentdecationId | String | VARCHAR(255) | × | √ |   |   |   |               
  | aliasRequestedLocationId | String | VARCHAR(255) | × | √ |   | × |   |             
  | aliasSourcedLocationId | String | VARCHAR(255) | × | √ |   | × |   |               
  | LaStretideId | String | VARCHAR(255) | × | √ |   | × |   |                         
  | lotCommont | String | VARCHAR(255) | × | √ |   | × |   |                           
  | nextStepSeq | String | VARCHAR(255) | × | √ |   |   |   | xxx.1.xxx                
  | preStepSeq | String | VARCHAR(255) | × | √ |   |   |   | xxx.1.xxx                 
  | prevStepPerRetideId | String | VARCHAR(255) | × | √ |   | × |   |                  
  | recipeName | String | VARCHAR(255) | × | √ |   |   |   |                           
  | recipeFamily | String | VARCHAR(255) | × | √ |   | × |   |                         
  | reticleId | String | VARCHAR(255) | × | √ |   | × |   |                            
  | stepPescription | String | VARCHAR(255) | × | √ |   |   |   |                      
  | yeReviewSpecGroup | String | VARCHAR(255) | × | √ |   | × |   |                    
  | originalPpId | String | VARCHAR(255) | × | √ |   | × |   |                         
  | auumulatedReworkCount | Integer | Number(132) | × | √ |   |   |   |                
  | altorStepCount | Integer | Number(132) | × | √ |   | × |   |                       
  | cleaningCount | Integer | Number(132) | × | √ |   | × |   |                        
  | fabFutureActions | Integer | Number(132) | × | √ |   |   | O |                     
  | groupRunOrderByLot | Integer | Number(132) | × | √ |   | × |   |                   
  | totalReworkCount | Integer | Number(132) | × | √ |   | × |   |                     
  | autoReviewMaxWaferCount | Integer | Number(132) | × | √ |   | × |   |              
  | waferType | String | VARCHAR2(100) | × | √ |   | × |   |                           
  | steperCode | String | VARCHAR(81) | × | √ |   | × |   |                            
  | ocapId | String | VARCHAR(80) | × | √ |   | × |   |                                
  | lastaStreworkPlanId | String | VARCHAR(51) | × | √ |   |   |   |                   
  | parent | String | VARCHAR(45) | × | √ |   | × |   |                                
  | prevstegHisRef | String | VARCHAR(45) | × | √ |   | × |   |                        
  | responsibleOwner | String | VARCHAR(45) | × | √ |   | × |   |                      
  | specRef | String | VARCHAR(45) | × | √ |   |   | uuid |                            
  | dedicatedFlag | String | VARCHAR(40) | × | √ |   |   | uuid |                      
  | appointdEqpId | String | VARCHAR(40) | × | √ |   |   |   |                         
  | bankId | String | VARCHAR(40) | × | √ |   | × |   |                                
  | contaminationLevel | String | VARCHAR(40) | × | √ |   | × |   |                    
  | costCentor | String | VARCHAR(40) | × | √ |   | × |   |                            
  | currentDeviceId | String | VARCHAR(40) | × | √ |   | × |   |                       
  | currentDeviceType | String | VARCHAR(40) | × | √ |   | × |   |                     
  | currentEqpArea | String | VARCHAR(40) | × | √ |   |   |   |                        
  | currentLocationID | String | VARCHAR(40) | × | √ |   | × |   |                     
  | currentLocationType | String | VARCHAR(40) | × | √ |   | × |   |                   
  | currentPortId | String | VARCHAR(40) | × | √ |   |   |   |                         
  | currentSubLocationId | String | VARCHAR(40) | × | √ |   | × |   |                  
  | customerId | String | VARCHAR(40) | × | √ |   | × |   |                            
  | destArea | String | VARCHAR(40) | × | √ |   | × |   |                              
  | destEqpName | String | VARCHAR(40) | × | √ |   | × |   |                           
  | destEqpPortId | String | VARCHAR(40) | × | √ |   | × |   |                         
  | destStockerId | String | VARCHAR(40) | × | √ |   | × |   |                         
  | destStockerPortId | String | VARCHAR(40) | × | √ |   | × |   |                     
  | destSubarea | String | VARCHAR(40) | × | √ |   | × |   |                           
  | displayState | String | VARCHAR(40) | × | √ |   |   | ulast |                      
  | edcName | String | VARCHAR(40) | × | √ |   | × |   |                               
  | edcPlanName | String | VARCHAR(40) | × | √ |   | × |   |                           
  | edcPlanRedision | String | VARCHAR(40) | × | √ |   | × |   |                       
  | exChangeFoupId | String | VARCHAR(40) | × | √ |   | × |   |                        
  | extraStatus | String | VARCHAR2(40) | × | √ |   |   |   |                          
  | futureActionGroup | String | VARCHAR2(40) | × | √ |   | × |   |                    
  | grade | String | VARCHAR2(40) | × | √ |   | × |   |                                
  | groupRunCategory | String | VARCHAR2(40) | × | √ |   | × |   |                     
  | lastEqpName | String | VARCHAR2(40) | × | √ |   | × |   |                          
  | lotKind | String | VARCHAR2(40) | × | √ |   |   | normal |                         
  | lotKindSubset | String | VARCHAR2(40) | × | √ |   | × |   |                        
  | mcsBatChId | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | mcsCarrierStatus | String | VARCHAR2(40) | × | √ |   | × |   |                     
  | mcsJobId | String | VARCHAR2(40) | × | √ |   | × |   |                             
  | mcsJobReqecter | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | measureType | String | VARCHAR2(40) | × | √ |   | × |   |                          
  | nextResourceType | String | VARCHAR2(40) | × | √ |   |   |   |                     
  | nextStepPath | String | VARCHAR2(40) | × | √ |   | × |   |                         
  | persistBatChId | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | prevPhysicleLocation | String | VARCHAR2(40) | × | √ |   | × |   |                 
  | prevProcessLocation | String | VARCHAR2(40) | × | √ |   | × |   |                  
  | prevStepPerEqp | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | processLocation | String | VARCHAR2(40) | × | √ |   | × |   |                      
  | processSpeedByQTime | String | VARCHAR2(40) | × | √ |   |   | normal |             
  | recipeType | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | requestedDeviveId | String | VARCHAR2(40) | × | √ |   | × |   |                    
  | requestedDeviceType | String | VARCHAR2(40) | × | √ |   | × |   |                  
  | requestedLocationId | String | VARCHAR2(40) | × | √ |   | × |   |                  
  | requestedLocationType | String | VARCHAR2(40) | × | √ |   | × |   |                
  | requiredCapability | String | VARCHAR2(40) | × | √ |   |   |   |                   
  | reservedEqpName | String | VARCHAR2(40) | × | √ |   | × |   |                      
  | reservedPortId | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | resourceType | String | VARCHAR2(40) | × | √ |   |   |   |                         
  | reticleSet | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | runCarelId | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | salesOrder | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | sCheduledPlanId | String | VARCHAR2(40) | × | √ |   |   |   |                      
  | sourceDeviceId | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | sourceDeviceType | String | VARCHAR2(40) | × | √ |   | × |   |                     
  | sourceLocationId | String | VARCHAR2(40) | × | √ |   | × |   |                     
  | sourceLocationType | String | VARCHAR2(40) | × | √ |   | × |   |                   
  | sourceMaterialType | String | VARCHAR2(40) | × | √ |   | × |   |                   
  | startHoldReason | String | VARCHAR2(40) | × | √ |   |   |   |                      
  | teChnology | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | traChingUser | String | VARCHAR2(40) | × | √ |   | × |   |                         
  | verifyFoupFlag | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | wtcBatChSize | String | VARCHAR2(40) | × | √ |   | × |   |                         
  | wtcControlType | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | reticleCarrier | String | VARCHAR(40) | × | √ |   | × |   |                        
  | wtcGrouping | String | VARCHAR(40) | × | √ |   | × |   |                           
  | wtcEqpBatChEqp | String | VARCHAR(40) | × | √ |   | × |   |                        
  | wtcRqpGrouping | String | VARCHAR(40) | × | √ |   | × |   |                        
  | dummyType | String | VARCHAR(40) | × | √ |   | × |   |                             
  | startRun | String | VARCHAR(40) | × | √ |   | × |   |                              
  | sortType | String | VARCHAR(40) | × | √ |   | × |   |                              
  | waferLevelHealthwcount | String | VARCHAR(40) | × | √ |   | × |   |                
  | ws2Version | String | VARCHAR(40) | × | √ |   | × |   |                            
  | ws3Version | String | VARCHAR(40) | × | √ |   | × |   |                            
  | wsttoplanid | String | VARCHAR(40) | × | √ |   | × |   |                           
  | wsttoproductId | String | VARCHAR(40) | × | √ |   | × |   |                        
  | pdcFlag | String | VARCHAR(40) | × | √ |   | × |   |                               
  | intgernalPriority | String | VARCHAR(20) | × | √ |   | × |   |                     
  | samplingGrp | String | VARCHAR(20) | × | √ |   | × |   |                           
  | skipFlag | String | VARCHAR(20) | × | √ |   | × |   |                              
  | sorterCode | String | VARCHAR(20) | × | √ |   | × |   |                            
  | customerCommitDate | Date | CHAR(18) | × | √ |   |   |   | DD/MM/yyyy              
  | mcsJobCreatedDateTime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx 
  | arriveTime | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD xxxxxxxxx            
  | originalArriveTime | String | CHAR(18) | × | √ |   | × |   |                       
  | reticleJobInDateTime | String | CHAR(18) | × | √ |   | × |   |                     
  | ruleSetTime | String | CHAR(18) | × | √ |   | × |   |                              
  | plannedStarDate | String | CHAR(18) | × | √ |   |   |   | yyyyMMDD                 
  | mcsPriority | String | CHAR(8) | × | √ |   | × |   |                               
  | dcollRequiredFlag | String | CHAR(18) | × | √ |   |   | F |                        
  | inConStraint | String | CHAR(8) | × | √ |   |   | F |                              
  | inContamination | String | CHAR(2) | × | √ |   |   | F |                           
  | inFlashFlag | String | CHAR(1) | × | √ |   |   | F |                               
  | inFutureActionFlag | String | CHAR(1) | × | √ |   |   | F |                        
  | inPslot | String | CHAR(1) | × | √ |   |   | F |                                   
  | inQTimeFlag | String | CHAR(1) | × | √ |   |   | F |                               
  | inEngJobPrep | String | CHAR(1) | × | √ |   |   | F |                              
  | resourceKind | String | CHAR(1) | × | √ |   |   | F |                              
  | startHoldFlag | String | CHAR(1) | × | √ |   |   | F |                             
  | trackable | String | CHAR(1) | × | √ |   |   | F |                                 
  | wtcFillDummyFlag | String | CHAR(1) | × | √ |   | × |   |                          
  | ignoreDoubleRun | String | CHAR(1) | × | √ |   | × |   |                           
  | randomnizeFlag | String | CHAR(1) | × | √ |   |   | F |                            
  | wtcEqpBatChFlag | String | CHAR(1) | × | √ |   | × |   |                           
  | ChkWaferLevelhealth | String | CHAR(1) | × | √ |   |   |   |                       
  | isprever | String | CHAR(1) | × | √ |   | × |   |                                  
  | serterSplitDoneForWst | String | CHAR(1) | × | √ |   | × |   |                     
  | indoma | String | CHAR(1) | × | √ |   |   | F |                                    
  | isPackaged | String | CHAR(1) | × | √ |   | × |   |                                
  | autoYeReviewSelWaferType | String | CHAR(1) | × | √ |   | × |   |                  
  |   |   |   |   |   |   |   |   |                                                    
FwEqpCurrentState | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |              
  | capacity | Integer | Number(132) | × | √ |   |   | 0 |                             
  | activeVersion | Integer | Number(132) | × | √ |   |   | 1 |                        
  | fwTimeStamp | Integer | Number(132) | × | √ |   |   |   |                          
  | stepId | String | VARCHAR(51) | × | √ |   | × |   |                                
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   | uuid |                 
  | lastTxnId | String | VARCHAR(45) | × | √ |   |   | uuid |                          
  | equipmentName | String | VARCHAR2(40) | × | √ |   |   |   |                        
  | state | String | VARCHAR2(40) | × | √ |   |   |   |                                
  | capability | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | unstOfCapacity | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | useName | String | VARCHAR2(40) | × | √ |   |   |   |                              
  | lotName | String | VARCHAR2(40) | × | √ |   | × |   |                              
  | eqpType | String | VARCHAR2(40) | × | √ |   |   |   |                              
  | reasonCode | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | lastStateModel | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | nickName | String | VARCHAR2(40) | × | √ |   | × |   |                             
  | previousState | String | VARCHAR2(40) | × | √ |   |   |   |                        
  | time | Instante | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS               
  | status | Boolean | CHAR(1) | × | √ |   |   | F |                                   
  | reserved | Boolean | CHAR(1) | × | √ |   |   | F |                                 
  | trackable | Boolean | CHAR(1) | × | √ |   |   | F |                                
  |   |   |   |   |   |   |   |   |                                                    
FwEqpEquipment01 | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |               
  | name | String | VARCHAR(45) | × | × |   |   |   |                                  
  | activeVersion | Integer | Number(132) | × | √ |   |   |   |                        
  | nextVersion | Integer | Number(132) | × | √ |   |   |   |                          
  | fwTimeStamp | Integer | Number(132) | × | √ |   |   |   |                          
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   |   |                    
  | eqpType | String | VARCHAR2(40) | × | √ | FwEqpType(sysId) |   |   |               
  | currentState | String | VARCHAR(45) | × | √ | FwEqpCurrentState |   |   |          
  | templateId | String | VARCHAR(45) | × | √ |   |   |   |                            
  | nickname | String | VARCHAR(45) | × | √ |   |   |   |                              
  | templateFlag | Boolean | CHAR(1) | × | √ |   |   |   |                             
  |   |   |   |   |   |   |   |   |                                                    
FabEqpEquipment | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                
  | comments | String | VARCHAR2(255) | × | √ |   |   |   |                            
  | contaminationLevel | String | VARCHAR(255) | × | √ |   |   |   |                   
  | eqpApplicationListener | String | VARCHAR(255) | × | √ |   | × |   |               
  | bathRecordId | String | VARCHAR(255) | × | √ |   | √ |   |                         
  | duringBufferCapacity | Integer | Number(132) | × | √ |   |   | 0 |                 
  | matCapacity | Integer | Number(132) | × | √ |   |   |   |                          
  | minDuringQty | Integer | Number(132) | × | √ |   |   |   |                         
  | reservationJobCount | Integer | Number(132) | × | √ |   |   |   |                  
  | bufferCapacity | Integer | Number(132) | × | √ |   |   |   |                       
  | edcPlanRevision | Integer | Number(132) | × | √ |   |   |   |                      
  | floor | Integer | Number(132) | × | √ |   |   |   |                                
  | maxBatCh | Integer | Number(132) | × | √ |   |   |   |                             
  | maxBatChCarriers | Integer | Number(132) | × | √ |   |   |   |                     
  | maxBatChWafers | Integer | Number(132) | × | √ |   |   |   |                       
  | minBatChCarriers | Integer | Number(132) | × | √ |   |   |   |                     
  | minBatChWafers | Integer | Number(132) | × | √ |   |   |   |                       
  | remainingwafertriggercount | Integer | Number(132) | × | √ |   |   |   |           
  | groupRunCategory | String | VARCHAR2(128) | × | √ |   | × |   |                    
  | defaultClientId | String | VARCHAR(80) | × | √ |   | × |   |                       
  | parent | String | VARCHAR(45) | × | √ |   |   | uuid |                             
  | associatedEqp | String | VARCHAR(40) | × | √ |   | × |   |                         
  | b1SystemName | String | VARCHAR(40) | × | √ |   | × |   |                          
  | bayOhbGrj | String | VARCHAR(40) | × | √ |   |   |   |                             
  | bufferType | String | VARCHAR(40) | × | √ |   |   | NTB |                          
  | dedscatedOhbGrp | String | VARCHAR(40) | × | √ |   |   |   | xxxx.xxxx             
  | dummybufferType | String | VARCHAR(40) | × | √ |   |   |   |                       
  | loadPortCanserKind | String | VARCHAR(40) | × | √ |   | × |   |                    
  | loadPortModeControl | String | VARCHAR(40) | × | √ |   |   | all |                 
  | maxLsmitPpIdlength | String | VARCHAR(40) | × | √ |   | × |   |                    
  | ohbGroup | String | VARCHAR(40) | × | √ |   | × |   |                              
  | ohbType | String | VARCHAR(40) | × | √ |   | × |   |                               
  | owningFab | String | VARCHAR(40) | × | √ |   |   | A |                             
  | receiveViolations | String | VARCHAR(40) | × | √ |   | × |   |                     
  | recipePostFix | String | VARCHAR(40) | × | √ |   |   | 0 |                         
  | ruleVioLoca | String | VARCHAR(40) | × | √ |   | × |   |                           
  | shareble | String | VARCHAR(40) | × | √ |   | × |   |                              
  | shareToFab | String | VARCHAR(40) | × | √ |   | × |   |                            
  | site | String | VARCHAR(40) | × | √ |   |   | As |                                 
  | specVioLoca | String | VARCHAR(40) | × | √ |   | × |   |                           
  | area | String | VARCHAR2(40) | × | √ |   | × |   |                                 
  | constuctType | String | VARCHAR2(40) | × | √ |   |   | Track |                     
  | defaultStockerId | String | VARCHAR2(40) | × | √ |   |   |   |                     
  | defaultStockePort | String | VARCHAR2(40) | × | √ |   | × |   |                    
  | edcPlanName | String | VARCHAR2(40) | × | √ |   | × |   |                          
  | eqpModel | String | VARCHAR2(40) | × | √ |   |   |   |                             
  | logicalId | String | VARCHAR2(40) | × | √ |   | × |   |                            
  | nessageType | String | VARCHAR2(40) | × | √ |   |   |   |                          
  | portType | String | VARCHAR2(40) | × | √ |   |   |   |                             
  | processTyper | String | VARCHAR2(40) | × | √ |   |   | Process |                   
  | subArea | String | VARCHAR2(40) | × | √ |   | × |   |                              
  | trackingMode | String | VARCHAR2(40) | × | √ |   |   | Wafer |                     
  | trackingUnit | String | VARCHAR2(40) | × | √ |   |   | Lot |                       
  | usageCountTriggeredBy | String | VARCHAR2(40) | × | √ |   | × |   |                
  | swrFlag | String | VARCHAR2(40) | × | √ |   | × |   |                              
  | keystateChildeqp | String | VARCHAR2(40) | × | √ |   | × |   |                     
  | supportAutoJobPrep | String | VARCHAR2(40) | × | √ |   | × |   |                   
  | preCheckSystem | String | VARCHAR2(40) | × | √ |   | × |   |                       
  | couplePort | String | VARCHAR2(40) | × | √ |   | × |   |                           
  | jcbPrepDispatCher | String | CHAR(10) | × | √ |   |   | RID |                      
  | allowPartialRequired | String | CHAR(1) | × | √ |   |   | F |                      
  | CheckPaddsfe | String | CHAR(1) | × | √ |   |   | F |                              
  | groupFlag | String | CHAR(1) | × | √ |   |   | F |                                 
  | lastEdcStep | String | CHAR(1) | × | √ |   |   | F |                               
  | readWritePreviousEntries | String | CHAR(1) | × | √ |   |   | F |                  
  | requirePreCheck | String | CHAR(1) | × | √ |   |   | F |                           
  | trackableNecessaryFlag | String | CHAR(1) | × | √ |   |   | F |                    
  | ztoRecipeForAllChambersUp | String | CHAR(1) | × | √ |   |   | F |                 
  | allowMultiLotFlag | String | CHAR(1) | × | √ |   |   | F |                         
  | allowMultiPpId | String | CHAR(1) | × | √ |   |   | F |                            
  | askBoatThb | String | CHAR(1) | × | √ |   |   | F |                                
  | createFurnaceLotFlag | String | CHAR(1) | × | √ |   |   | F |                      
  | maxqueuecount | String | CHAR(18) | × | √ |   |   |   |                            
  | moduleTrackingMode | String | CHAR(1) | × | √ |   |   | F |                        
  | pnmDcollRequiredFlag | String | CHAR(1) | × | √ |   |   | F |                      
  | randomizeFlag | String | CHAR(1) | × | √ |   |   | F |                             
  | dedicatedPpId | String | CHAR(1) | × | √ |   |   | F |                             
  | isTopLoadPort | String | CHAR(1) | × | √ |   |   | F |                             
  | isSupportManualProcStat | String | CHAR(1) | × | √ |   | × |   |                   
  | n2purgeFlag | String | CHAR(1) | × | √ |   |   | 0 |                               
  | iStriggerrecorvery | String | CHAR(1) | × | √ |   |   | F |                        
  | isDummyEqp | String | CHAR(1) | × | √ |   |   | F |                                
  | r2rFlag | String | CHAR(1) | × | √ |   |   | F |                                   
  | enableCheckChamberCapability | String | CHAR(1) | × | √ |   |   | F |              
  | enableRtmsInspectionByLot | String | CHAR(1) | × | √ |   |   | F |                 
  |   |   |   |   |   |   |   |   |                                                    
FwEgpState | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                     
  | description | String | VARCHAR2(255) | × | √ |   |   |   |                         
  | fwTimeStamp | Integer | Number(132) | × | √ |   |   | 1 |                          
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   |   |                    
  | exitRule | String | VARCHAR(45) | × | √ |   |   |   | xxx.1.xxx                    
  | name | String | VARCHAR(40) | × | √ |   |   |   |                                  
  | stateModel | String | VARCHAR(40) | × | √ |   |   |   |                            
  | modifiable | String | CHAR(1) | × | √ |   |   | F |                                
  | entryRule | String | VARCHAR(40) | × | √ |   |   |   | xxx.1.xxx                   
  |   |   |   |   |   |   |   |   |                                                    
FwEgpType | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                      
  | description | String | VARCHAR2(255) | × | √ |   |   |   |                         
  | capacity | Integer | Number(132) | × | √ |   |   |   |                             
  | fwTimeStamp | Integer | Number(132) | × | √ |   |   |   |                          
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   |   |                    
  | name | String | VARCHAR(40) | × | √ |   |   |   |                                  
  | owner | String | VARCHAR(40) | × | √ |   |   |   |                                 
  | unitOfCapacity | String | VARCHAR(40) | × | √ |   | × |   |                        
  |   |   |   |   |   |   |   |   |                                                    
FwLot | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                          
  | appId | String |   | × | × |   |   |   |                                           
  | holdState | Entity | VARCHAR2(45) | × | √ | FwHoldRelease | × |   |                
  | lastTxnId | Entity | VARCHAR2(45) | × | √ | FwWipTransaction |   |   |             
  | portProgId | String | VARCHAR2(255) | × | √ |   | × |   |                          
  | adhocPlanGroup | String | VARCHAR2(255) | × | √ |   | × |   |                      
  | futureActions | Integer | Number(132) | × | √ |   |   | 0 |                        
  | reworkCounter | Integer | Number(132) | × | √ |   |   | 0 |                        
  | componentQty | Integer | Number(132) | × | √ |   |   | 25 |                        
  | defectComponentQty | Integer | Number(132) | × | √ |   |   |   |                   
  | capacityQty | Integer | Number(132) | × | √ |   |   |   |                          
  | startComponentQty | Integer | Number(132) | × | √ |   |   |   |                    
  | subCompTotalQty | Integer | Number(132) | × | √ |   |   |   |                      
  | numChildren | Integer | Number(132) | × | √ |   |   |   |                          
  | priority | Integer | Number(132) | × | √ |   |   |   |                             
  | adhocPlanDonth | Integer | Number(132) | × | √ |   |   |   |                       
  | lastTxnSequence | Integer | Number(132) | × | √ |   |   |   |                      
  | fwTimeStamp | Integer | Number(132) | × | √ |   |   |   |                          
  | lastStepId | String | VARCHAR(51) | × | √ |   | × |   |                            
  | holdState | String | VARCHAR(45) | × | √ |   | × |   |                             
  | lastTrackOutTxnId | String | VARCHAR(40) | × | √ |   | × |   |                     
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   | uuid |                 
  | lastTxnId | String | VARCHAR(45) | × | √ |   |   | uuid |                          
  | lastTrackintxnId | String | VARCHAR(45) | × | √ |   | × |   |                      
  | physicalLocation | String | VARCHAR(40) | × | √ |   |   | BO1 |                    
  | physicalStatus | String | VARCHAR(40) | × | √ |   |   | InFab |                    
  | lastLocation | String | VARCHAR(40) | × | √ |   |   |   |                          
  | planName | String | VARCHAR(40) | × | √ |   |   |   |                              
  | productName | String | VARCHAR(40) | × | √ |   |   |   |                           
  | conStructType | String | VARCHAR(40) | × | √ |   |   |   |                         
  | lotType | String | VARCHAR(40) | × | √ |   |   |   |                               
  | orderNumber | String | VARCHAR(40) | × | √ |   | × |   |                           
  | processSpeed | String | VARCHAR(40) | × | √ |   |   | normal |                     
  | vendorId | String | VARCHAR(40) | × | √ |   |   |   |                              
  | vendorLotId | String | VARCHAR2(2000) | × | √ |   |   |   |                        
  | transportId | String | VARCHAR(40) | × | √ |   |   |   |                           
  | materialType | String | VARCHAR(40) | × | √ |   |   |   |                          
  | currentArea | String | VARCHAR(40) | × | √ |   | × |   |                           
  | proccessingStatus | String | VARCHAR(40) | × | √ |   |   |   |                     
  | adhocPlanName | String | VARCHAR2(40) | × | √ |   |   |   |                        
  | owningSite | String | VARCHAR2(40) | × | √ |   |   | A |                           
  | currentSite | String | VARCHAR2(40) | × | √ |   |   | A |                          
  | trackOutTime | Instante | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS       
  | lastTransactionTime | Instante | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS
  | planRevision | String | CHAR(10) | × | √ |   |   | 1 |                             
  | productRevision | String | CHAR(10) | × | √ |   |   | 1 |                          
  | adhocPlanRevision | String | CHAR(10) | × | √ |   |   | 0 |                        
  | startTime | Time | CHAR(9) | × | √ |   |   |   | HH:mm:ss                          
  | startDate | Date | CHAR(8) | × | √ |   |   |   | DD/MM/yyyy                        
  | dueDate | Date | CHAR(8) | × | √ |   |   |   | DD/MM/yyyy                          
  | sCheduledCompleteDate | Date | CHAR(8) | × | √ |   |   |   | DD/MM/yyyy            
  | unitTrace | Boolean | CHAR(1) | × | √ |   | × | × |                                
  | isInCompMode | Boolean | CHAR(1) | × | √ |   |   | F |                             
  | canMoveTheLotOu | Boolean | CHAR(1) | × | √ |   |   | F |                          
  |   |   |   |   |   |   |   |   |                                                    
FwWipStep | sysId | String | VARCHAR(45) | √ | × |   |   | uuid |                      
  | handle | String | VARCHAR(255) | × | √ |   |   |   | xxx.1.xxx                     
  | partProgId | String | VARCHAR(255) | × | √ |   | × |   |                           
  | stageName | String | VARCHAR(255) | × | √ |   |   |   |                            
  | stageNumber | String | VARCHAR(255) | × | √ |   | × |   |                          
  | description | String | VARCHAR2(255) | × | √ |   |   |   |                         
  | compositeHandle | String | VARCHAR2(255) | × | √ |   |   |   |                     
  | currentRuleIndex | Integer | Number(132) | × | √ |   |   |   |                     
  | currentCount | Integer | Number(132) | × | √ |   |   |   |                         
  | trackInQty | Integer | Number(132) | × | √ |   |   |   |                           
  | trackOutQty | Integer | Number(132) | × | √ |   |   |   |                          
  | startQty | Integer | Number(132) | × | √ |   |   |   |                             
  | currentQty | Integer | Number(132) | × | √ |   |   |   |                           
  | subplanId | String | VARCHAR(51) | × | √ |   |   |   |                             
  | trackintxn | String | VARCHAR(45) | × | √ |   | × |   |                            
  | trackOutTxn | String | VARCHAR(45) | × | √ |   | × |   |                           
  | lotObject | String | VARCHAR(45) | × | √ |   |   |   |                             
  | processOperation | String | VARCHAR(45) | × | √ |   |   |   |                      
  | extendedProperties | String | VARCHAR(45) | × | √ |   |   |   |                    
  | stepRef | String | VARCHAR(45) | × | √ |   |   |   |                               
  | lastHistory | String | VARCHAR(45) | × | √ |   |   |   |                           
  | location | String | VARCHAR(40) | × | √ |   |   |   |                              
  | trackInUser | String | VARCHAR(40) | × | √ |   | × |   |                           
  | trackOutUser | String | VARCHAR(40) | × | √ |   | × |   |                          
  | stepSeq | String | VARCHAR(40) | × | √ |   |   |   |                               
  | processOperationSeq | String | VARCHAR(40) | × | √ |   |   |   |                   
  | trackInLocation | String | VARCHAR(40) | × | √ |   | × |   |                       
  | processOperationId | String | VARCHAR(40) | × | √ |   |   |   |                    
  | stepName | String | VARCHAR(40) | × | √ |   |   |   |                              
  | processingState | String | VARCHAR(40) | × | √ |   |   |   |                       
  | timeHereSince | Instante | CHAR(18) | × | √ |   |   |   | DD/MM/YYYY HH:MM:SS      
  | trackintime | Instante | CHAR(18) | × | √ |   | × |   |                            
  | tackOutTime | Instante | CHAR(18) | × | √ |   | × |   |                            
  | startRunTime | Instante | CHAR(18) | × | √ |   | × |   |                           
  | endRunTime | Instante | CHAR(18) | × | √ |   | × |   |                             
  | stepRevisions | String | CHAR(10) | × | √ |   |   | 0 |                            
  | dispatChedFlag | Boolean | CHAR(1) | × | √ |   |   | F |                           
                                                                                       
                                                                                       
                                                                                       
