# Command tables

A script made this list from the `.komand` files: 2453 entries.
Do not edit by hand.


## `54641D/54641D.komand` — 54641D


### set (375)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Acquire_Complete` | `:ACQuire:COMPlete <value>` | unknown | yes |
| `Set_Average_Count` | `ACQuire:COUNt <count>` | integer |  |
| `Set_Averaging_Count` | `:ACQuire:COUNt <count>` | integer |  |
| `Set_Acquire_Mode` | `:ACQuire:MODE <value>` | enum | yes |
| `Set_Acquire_Mode_ETIMe` | `:ACQuire:MODE ETIMe` |  | yes |
| `Set_Acquire_Mode_RTIMe` | `:ACQuire:MODE RTIMe` |  | yes |
| `Set_Points` | `ACQuire:POINts <points>` | integer |  |
| `Set_Acquire_Type` | `ACQuire:TYPE <type>` | enum |  |
| `Set_Acquire_Mode_AVERage` | `:ACQuire:TYPE AVERage` | none |  |
| `Set_Acquire_Type_AVERage` | `ACQuire:TYPE AVERage` |  | yes |
| `Set_Acquire_Mode_HRESolution` | `:ACQuire:TYPE HRESolution` | none |  |
| `Set_Acquire_Mode_NORMal` | `:ACQuire:TYPE NORMal` | none |  |
| `Set_Acquire_Type_NORMal` | `ACQuire:TYPE NORMal` |  | yes |
| `Set_Acquire_Mode_PEAK` | `:ACQuire:TYPE PEAK` | none |  |
| `Set_Acquire_Type_PEAK` | `ACQuire:TYPE PEAK` |  | yes |
| `Set_Calibrate_Label` | `:CALibrate:LABel <value>` | unknown | yes |
| `CH1_BWLimit` | `:CHANnel1:BWLimit <state>` | bool |  |
| `CH1_BWLimit_OFF` | `:CHANnel1:BWLimit OFF` |  | yes |
| `CH1_BWLimit_ON` | `:CHANnel1:BWLimit ON` |  | yes |
| `CH1_Coupling` | `:CHANnel1:COUPling <coupling>` | enum |  |
| `Set_Channel_Coupling` | `:CHANNEL1:COUPLING <value>` | enum | yes |
| `CH1_Coupling_AC` | `:CHANnel1:COUPling AC` |  | yes |
| `Set_Channel_Coupling_AC` | `:CHANNEL1:COUPLING AC` |  | yes |
| `CH1_Coupling_DC` | `:CHANnel1:COUPling DC` |  | yes |
| `Set_Channel_Coupling_DC` | `:CHANNEL1:COUPLING DC` |  | yes |
| `CH1_Invert` | `:CHANnel1:INVert <state>` | bool |  |
| `CH1_Invert_OFF` | `:CHANnel1:INVert OFF` |  | yes |
| `CH1_Invert_ON` | `:CHANnel1:INVert ON` |  | yes |
| `CH1_Label` | `:CHANnel1:LABel <string>` | string |  |
| `CH1_Offset` | `:CHANnel1:OFFSet <offset>` | numeric |  |
| `CH1_Probe` | `:CHANnel1:PROBe <attenuation>` | numeric |  |
| `Set_Channel_Range` | `CHANnel1:RANGe <range>` | numeric |  |
| `CH1_Scale` | `:CHANnel1:SCALe <scale>` | numeric |  |
| `CH2_BWLimit` | `:CHANnel2:BWLimit <state>` | bool |  |
| `CH2_BWLimit_OFF` | `:CHANnel2:BWLimit OFF` |  | yes |
| `CH2_BWLimit_ON` | `:CHANnel2:BWLimit ON` |  | yes |
| `CH2_Coupling` | `:CHANnel2:COUPling <coupling>` | enum |  |
| `CH2_Coupling_AC` | `:CHANnel2:COUPling AC` |  | yes |
| `CH2_Coupling_DC` | `:CHANnel2:COUPling DC` |  | yes |
| `CH2_Invert` | `:CHANnel2:INVert <state>` | bool |  |
| `CH2_Invert_OFF` | `:CHANnel2:INVert OFF` |  | yes |
| `CH2_Invert_ON` | `:CHANnel2:INVert ON` |  | yes |
| `CH2_Label` | `:CHANnel2:LABel <string>` | string |  |
| `CH2_Offset` | `:CHANnel2:OFFSet <offset>` | numeric |  |
| `CH2_Probe` | `:CHANnel2:PROBe <attenuation>` | numeric |  |
| `CH2_Scale` | `:CHANnel2:SCALe <scale>` | numeric |  |
| `Set_Bandwidth_Limit` | `CHANnel<n>:BWLimit <state>` | bool |  |
| `Set_Coupling` | `:CHANnel<n>:COUPling <coupling>` | enum |  |
| `Set_Display` | `:CHANnel<n>:DISPlay <state>` | bool |  |
| `Set_Impedance` | `CHANnel<n>:IMPedance <imp>` | enum |  |
| `Set_Invert` | `CHANnel<n>:INVert <state>` | bool |  |
| `Set_Channel_Offset` | `:CHANnel<n>:OFFSet <offset>` | numeric | yes |
| `Set_Probe` | `:CHANnel<n>:PROBe <atten>` | numeric |  |
| `Set_Probe_Skew` | `:CHANnel<n>:PROBe:SKEW <value>` | numeric | yes |
| `Set_Channel_Scale` | `:CHANnel<n>:SCALe <scale>` | numeric | yes |
| `Set_Digital_Display` | `DIGital<n>:DISPlay <state>` | bool |  |
| `Set_Digital_Label` | `DIGital<n>:LABel <label>` | unknown |  |
| `Set_Digital_Position` | `DIGital<n>:POSition <pos>` | numeric |  |
| `Set_Display_Data` | `:DISPlay:DATA <value>` | block | yes |
| `Set_Display_Label` | `:DISPlay:LABel <value>` | unknown | yes |
| `Set_Display_Persistence` | `DISPlay:PERSistence <value>` | numeric | yes |
| `Set_Display_Source` | `:DISPlay:SOURce <value>` | enum | yes |
| `Set_Display_Source_PMEMory0` | `:DISPlay:SOURce PMEMory0` |  | yes |
| `Set_Display_Source_PMEMory1` | `:DISPlay:SOURce PMEMory1` |  | yes |
| `Set_Display_Source_PMEMory2` | `:DISPlay:SOURce PMEMory2` |  | yes |
| `Set_Display_Vectors` | `DISPlay:VECTors <value>` | unknown | yes |
| `Set_External_Bwlimit` | `:EXTernal:BWLimit <value>` | bool | yes |
| `Set_External_Bwlimit_OFF` | `:EXTernal:BWLimit OFF` |  | yes |
| `Set_External_Bwlimit_ON` | `:EXTernal:BWLimit ON` |  | yes |
| `Set_External_Impedance` | `EXTernal:IMPedance <value>` | enum | yes |
| `Set_External_Impedance_FIFTy` | `EXTernal:IMPedance FIFTy` |  | yes |
| `Set_External_Impedance_ONEMeg` | `EXTernal:IMPedance ONEMeg` |  | yes |
| `Set_External_Probe` | `:EXTernal:PROBe <value>` | numeric | yes |
| `Set_External_Range` | `:EXTernal:RANGe <value>` | numeric | yes |
| `Set_External_Units` | `:EXTernal:UNITs <value>` | enum | yes |
| `Set_External_Units_AMPere` | `:EXTernal:UNITs AMPere` |  | yes |
| `Set_External_Units_VOLT` | `:EXTernal:UNITs VOLT` |  | yes |
| `Set_Center_Frequency` | `:FUNCtion:CENTer <frequency>` | numeric |  |
| `Set_Math_Display` | `:FUNCtion:DISPlay <state>` | bool | yes |
| `Set_Math_Display_OFF` | `:FUNCtion:DISPlay OFF` |  | yes |
| `Set_Math_Display_ON` | `:FUNCtion:DISPlay ON` |  | yes |
| `Set_Math_Offset` | `:FUNCtion:OFFSet <offset>` | numeric |  |
| `Set_Function_Operation` | `FUNCtion:OPERation <op>` | enum |  |
| `Set_Operation` | `:FUNCtion:OPERation <operation>` | enum |  |
| `Set_Math_Operator` | `:FUNCtion:OPERation <value>` | enum | yes |
| `Set_Math_Operator_ADD` | `:FUNCtion:OPERation ADD` |  | yes |
| `Set_Math_Operator_DIFF` | `:FUNCtion:OPERation DIFF` |  | yes |
| `Set_Function_Operation_DIFFerentiate` | `FUNCtion:OPERation DIFFerentiate` |  | yes |
| `Set_Operation_DIFFerentiate` | `:FUNCtion:OPERation DIFFerentiate` |  | yes |
| `Set_Function_Operation_FFT` | `FUNCtion:OPERation FFT` |  | yes |
| `Set_Math_Operator_FFT` | `:FUNCtion:OPERation FFT` |  | yes |
| `Set_Operation_FFT` | `:FUNCtion:OPERation FFT` |  | yes |
| `Set_Math_Operator_INT` | `:FUNCtion:OPERation INT` |  | yes |
| `Set_Function_Operation_INTegrate` | `FUNCtion:OPERation INTegrate` |  | yes |
| `Set_Operation_INTegrate` | `:FUNCtion:OPERation INTegrate` |  | yes |
| `Set_Math_Operator_MULT` | `:FUNCtion:OPERation MULT` |  | yes |
| `Set_Function_Operation_MULTiply` | `FUNCtion:OPERation MULTiply` |  | yes |
| `Set_Operation_MULTiply` | `:FUNCtion:OPERation MULTiply` |  | yes |
| `Set_Function_Operation_SQRT` | `FUNCtion:OPERation SQRT` |  | yes |
| `Set_Operation_SQRT` | `:FUNCtion:OPERation SQRT` |  | yes |
| `Set_Math_Operator_SUBT` | `:FUNCtion:OPERation SUBT` |  | yes |
| `Set_Function_Operation_SUBTract` | `FUNCtion:OPERation SUBTract` |  | yes |
| `Set_Operation_SUBTract` | `:FUNCtion:OPERation SUBTract` |  | yes |
| `Set_Math_Range` | `:FUNCtion:RANGe <range>` | numeric |  |
| `Set_Math_Scale` | `:FUNCtion:RANGe <value>` | numeric | yes |
| `Set_Function_Reference` | `:FUNCtion:REFerence <value>` | numeric | yes |
| `Set_FFT_Scale` | `:FUNCtion:SCALe <scale>` | numeric |  |
| `Set_Source1` | `FUNCtion:SOURce1 <src>` | enum |  |
| `Set_Source2` | `FUNCtion:SOURce2 <src>` | enum |  |
| `Set_Span` | `:FUNCtion:SPAN <span>` | numeric |  |
| `Set_Window_FLATtop` | `:FUNCtion:WINDow FLATtop` | none |  |
| `Set_Window_HANNing` | `:FUNCtion:WINDow HANNing` | none |  |
| `Set_Window_RECTangular` | `:FUNCtion:WINDow RECTangular` | none |  |
| `Set_Hardcopy_Factors` | `:HARDcopy:FACTors <value>` | unknown | yes |
| `Set_Hardcopy_Ffeed` | `:HARDcopy:FFEed <value>` | unknown | yes |
| `Set_Hardcopy_Format` | `HARDcopy:FORMat <value>` | enum | yes |
| `Set_Hardcopy_Grayscale` | `:HARDcopy:GRAYscale <value>` | unknown | yes |
| `Set_Marker_Mode` | `MARKer:MODE <mode>` | enum |  |
| `Set_Marker_Mode_MANual` | `MARKer:MODE MANual` |  | yes |
| `Set_Marker_Mode_MEASurement` | `MARKer:MODE MEASurement` |  | yes |
| `Set_Marker_Mode_OFF` | `MARKer:MODE OFF` |  | yes |
| `Set_X1` | `MARKer:X1Position <pos>` | numeric |  |
| `Set_X2` | `MARKer:X2Position <pos>` | numeric |  |
| `Set_Y1` | `MARKer:Y1Position <lev>` | numeric |  |
| `Set_Y2` | `MARKer:Y2Position <lev>` | numeric |  |
| `Set_Measure_Count` | `:MEASure:COUNter <value>` | integer | yes |
| `Set_Measure_Thresholds` | `MEASure:DEFine:THResholds <mode>` | numeric |  |
| `Set_Measure_Delay` | `:MEASure:DELay <value>` | numeric | yes |
| `Set_Measure_Falltime` | `:MEASure:FALLtime <value>` | numeric | yes |
| `Set_Measure_Nwidth` | `:MEASure:NWIDth <value>` | unknown | yes |
| `Set_Measure_Overshoot` | `:MEASure:OVERshoot <value>` | unknown | yes |
| `Set_Measure_Phase` | `:MEASure:PHASe <value>` | unknown | yes |
| `Set_Measure_Preshoot` | `:MEASure:PREShoot <value>` | block | yes |
| `Set_Measure_Pwidth` | `:MEASure:PWIDth <value>` | unknown | yes |
| `Set_Measure_Show` | `:MEASure:SHOW <value>` | unknown | yes |
| `Set_Measure_Source` | `:MEASure:SOURce <source>` | enum |  |
| `Set_Measure_Source_CHANnel1` | `:MEASure:SOURce CHANnel1` |  | yes |
| `Set_Measure_Source_CHANnel2` | `:MEASure:SOURce CHANnel2` |  | yes |
| `Set_Measure_Source_DIGital0` | `:MEASure:SOURce DIGital0` |  | yes |
| `Set_Measure_Source_DIGital1` | `:MEASure:SOURce DIGital1` |  | yes |
| `Set_Measure_Source_DIGital10` | `:MEASure:SOURce DIGital10` |  | yes |
| `Set_Measure_Source_DIGital11` | `:MEASure:SOURce DIGital11` |  | yes |
| `Set_Measure_Source_DIGital12` | `:MEASure:SOURce DIGital12` |  | yes |
| `Set_Measure_Source_DIGital13` | `:MEASure:SOURce DIGital13` |  | yes |
| `Set_Measure_Source_DIGital14` | `:MEASure:SOURce DIGital14` |  | yes |
| `Set_Measure_Source_DIGital15` | `:MEASure:SOURce DIGital15` |  | yes |
| `Set_Measure_Source_DIGital2` | `:MEASure:SOURce DIGital2` |  | yes |
| `Set_Measure_Source_DIGital3` | `:MEASure:SOURce DIGital3` |  | yes |
| `Set_Measure_Source_DIGital4` | `:MEASure:SOURce DIGital4` |  | yes |
| `Set_Measure_Source_DIGital5` | `:MEASure:SOURce DIGital5` |  | yes |
| `Set_Measure_Source_DIGital6` | `:MEASure:SOURce DIGital6` |  | yes |
| `Set_Measure_Source_DIGital7` | `:MEASure:SOURce DIGital7` |  | yes |
| `Set_Measure_Source_DIGital8` | `:MEASure:SOURce DIGital8` |  | yes |
| `Set_Measure_Source_DIGital9` | `:MEASure:SOURce DIGital9` |  | yes |
| `Set_Measure_Source_EXTernal` | `:MEASure:SOURce EXTernal` |  | yes |
| `Set_Measure_Source_FUNCtion` | `:MEASure:SOURce FUNCtion` |  | yes |
| `Set_Measure_Tedge` | `:MEASure:TEDGe <value>` | unknown | yes |
| `Set_Measure_Tvalue` | `MEASure:TVALue <value>` | unknown | yes |
| `Set_Measure_Vamplitude` | `:MEASure:VAMPlitude <value>` | unknown | yes |
| `Set_Measure_Vbase` | `:MEASure:VBASe <value>` | unknown | yes |
| `Set_Measure_Vtop` | `:MEASure:VTOP <value>` | unknown | yes |
| `Set_Measure_Xmax` | `MEASure:XMAX <value>` | numeric | yes |
| `Set_Measure_Xmin` | `MEASure:XMIN <value>` | numeric | yes |
| `Set_Pod_Threshold` | `POD<n>:THReshold <thresh>` | numeric |  |
| `Set_System_Date` | `:SYSTem:DATE <value>` | unknown | yes |
| `Set_System_Dsp` | `SYSTem:DSP <string>` | string | yes |
| `Lock_Front_Panel` | `SYSTem:LOCK <state>` | bool |  |
| `Lock_Front_Panel_OFF` | `SYSTem:LOCK OFF` |  | yes |
| `Lock_Front_Panel_ON` | `SYSTem:LOCK ON` |  | yes |
| `Set_System_Time` | `:SYSTem:TIME <value>` | numeric | yes |
| `Set_Mode` | `TIMebase:MODE <mode>` | enum |  |
| `Set_Mode_MAIN` | `TIMebase:MODE MAIN` |  | yes |
| `Set_Mode_ROLL` | `TIMebase:MODE ROLL` |  | yes |
| `Set_Mode_WINDow` | `TIMebase:MODE WINDow` |  | yes |
| `Set_Mode_XY` | `TIMebase:MODE XY` |  | yes |
| `Set_Timebase_Delay` | `:TIMebase:POSition <delay>` | numeric | yes |
| `Set_Position` | `TIMebase:POSition <pos>` | numeric |  |
| `Set_Timebase_Position` | `:TIMebase:POSition <position>` | numeric |  |
| `Set_Timebase_Range` | `:TIMebase:RANGe <value>` | numeric | yes |
| `Set_Reference` | `TIMebase:REFerence <ref>` | enum |  |
| `Set_Reference_CENTer` | `TIMebase:REFerence CENTer` |  | yes |
| `Set_Reference_LEFT` | `TIMebase:REFerence LEFT` |  | yes |
| `Set_Reference_RIGHt` | `TIMebase:REFerence RIGHt` |  | yes |
| `Set_Timebase_Scale` | `:TIMebase:SCALe <scale>` | numeric |  |
| `Set_Window_Position` | `TIMebase:WINDow:POSition <pos>` | numeric |  |
| `Set_Timebase_Window_Range` | `:TIMebase:WINDow:RANGe <value>` | numeric | yes |
| `Set_Window_Scale` | `TIMebase:WINDow:SCALe <scale>` | numeric |  |
| `Set_Trigger_Can_Acknowledge` | `:TRIGger:CAN:ACKNowledge <value>` | unknown | yes |
| `Set_Trigger_Can_Pattern_Data` | `:TRIGger:CAN:PATTern:DATA <value>` | block | yes |
| `Set_Trigger_Can_Pattern_Id` | `TRIGger:CAN:PATTern:ID <value>` | unknown | yes |
| `Set_Trigger_Can_Pattern_Id_Mode` | `:TRIGger:CAN:PATTern:ID:MODE <value>` | enum | yes |
| `Set_Trigger_Can_Pattern_Id_Mode_EXTended` | `:TRIGger:CAN:PATTern:ID:MODE EXTended` |  | yes |
| `Set_Trigger_Can_Pattern_Id_Mode_STANdard` | `:TRIGger:CAN:PATTern:ID:MODE STANdard` |  | yes |
| `Set_Trigger_Can_Samplepoint` | `:TRIGger:CAN:SAMPlepoint <value>` | unknown | yes |
| `Set_Trigger_Can_Signal_Baudrate` | `:TRIGger:CAN:SIGNal:BAUDrate <value>` | unknown | yes |
| `Set_Trigger_Can_Source` | `:TRIGger:CAN:SOURce <value>` | enum | yes |
| `Set_Trigger_Can_Source_CHANnel1` | `:TRIGger:CAN:SOURce CHANnel1` |  | yes |
| `Set_Trigger_Can_Source_CHANnel2` | `:TRIGger:CAN:SOURce CHANnel2` |  | yes |
| `Set_Trigger_Can_Source_DIGital0` | `:TRIGger:CAN:SOURce DIGital0` |  | yes |
| `Set_Trigger_Can_Source_DIGital1` | `:TRIGger:CAN:SOURce DIGital1` |  | yes |
| `Set_Trigger_Can_Source_DIGital10` | `:TRIGger:CAN:SOURce DIGital10` |  | yes |
| `Set_Trigger_Can_Source_DIGital11` | `:TRIGger:CAN:SOURce DIGital11` |  | yes |
| `Set_Trigger_Can_Source_DIGital12` | `:TRIGger:CAN:SOURce DIGital12` |  | yes |
| `Set_Trigger_Can_Source_DIGital13` | `:TRIGger:CAN:SOURce DIGital13` |  | yes |
| `Set_Trigger_Can_Source_DIGital14` | `:TRIGger:CAN:SOURce DIGital14` |  | yes |
| `Set_Trigger_Can_Source_DIGital15` | `:TRIGger:CAN:SOURce DIGital15` |  | yes |
| `Set_Trigger_Can_Source_DIGital2` | `:TRIGger:CAN:SOURce DIGital2` |  | yes |
| `Set_Trigger_Can_Source_DIGital3` | `:TRIGger:CAN:SOURce DIGital3` |  | yes |
| `Set_Trigger_Can_Source_DIGital4` | `:TRIGger:CAN:SOURce DIGital4` |  | yes |
| `Set_Trigger_Can_Source_DIGital5` | `:TRIGger:CAN:SOURce DIGital5` |  | yes |
| `Set_Trigger_Can_Source_DIGital6` | `:TRIGger:CAN:SOURce DIGital6` |  | yes |
| `Set_Trigger_Can_Source_DIGital7` | `:TRIGger:CAN:SOURce DIGital7` |  | yes |
| `Set_Trigger_Can_Source_DIGital8` | `:TRIGger:CAN:SOURce DIGital8` |  | yes |
| `Set_Trigger_Can_Source_DIGital9` | `:TRIGger:CAN:SOURce DIGital9` |  | yes |
| `Set_Trigger_Can_Trigger` | `:TRIGger:CAN:TRIGger <value>` | unknown | yes |
| `Set_Trigger_Duration_Pattern` | `:TRIGger:DURation:PATTern <value>` | unknown | yes |
| `Set_Trigger_Duration_Qualifier` | `:TRIGger:DURation:QUALifier <value>` | unknown | yes |
| `Set_Trigger_Duration_Range` | `:TRIGger:DURation:RANGe <value>` | numeric | yes |
| `Set_Trigger_Level` | `:TRIGger:EDGE:LEVel <level>` | numeric |  |
| `Set_Edge_Slope` | `TRIGger:EDGE:SLOPe <slope>` | enum |  |
| `Set_Edge_Slope_NEGative` | `TRIGger:EDGE:SLOPe NEGative` |  | yes |
| `Set_Edge_Slope_POSitive` | `TRIGger:EDGE:SLOPe POSitive` |  | yes |
| `Set_Edge_Source` | `TRIGger:EDGE:SOURce <source>` | enum |  |
| `Set_Edge_Source_CH1` | `:TRIGger:EDGE:SOURce CHANnel1` | none |  |
| `Set_Edge_Source_CHANnel1` | `TRIGger:EDGE:SOURce CHANnel1` |  | yes |
| `Set_Edge_Source_CH2` | `:TRIGger:EDGE:SOURce CHANnel2` | none |  |
| `Set_Edge_Source_CHANnel2` | `TRIGger:EDGE:SOURce CHANnel2` |  | yes |
| `Set_Edge_Source_DIGital0` | `TRIGger:EDGE:SOURce DIGital0` |  | yes |
| `Set_Edge_Source_DIGital1` | `TRIGger:EDGE:SOURce DIGital1` |  | yes |
| `Set_Edge_Source_DIGital10` | `TRIGger:EDGE:SOURce DIGital10` |  | yes |
| `Set_Edge_Source_DIGital11` | `TRIGger:EDGE:SOURce DIGital11` |  | yes |
| `Set_Edge_Source_DIGital12` | `TRIGger:EDGE:SOURce DIGital12` |  | yes |
| `Set_Edge_Source_DIGital13` | `TRIGger:EDGE:SOURce DIGital13` |  | yes |
| `Set_Edge_Source_DIGital14` | `TRIGger:EDGE:SOURce DIGital14` |  | yes |
| `Set_Edge_Source_DIGital15` | `TRIGger:EDGE:SOURce DIGital15` |  | yes |
| `Set_Edge_Source_DIGital2` | `TRIGger:EDGE:SOURce DIGital2` |  | yes |
| `Set_Edge_Source_DIGital3` | `TRIGger:EDGE:SOURce DIGital3` |  | yes |
| `Set_Edge_Source_DIGital4` | `TRIGger:EDGE:SOURce DIGital4` |  | yes |
| `Set_Edge_Source_DIGital5` | `TRIGger:EDGE:SOURce DIGital5` |  | yes |
| `Set_Edge_Source_DIGital6` | `TRIGger:EDGE:SOURce DIGital6` |  | yes |
| `Set_Edge_Source_DIGital7` | `TRIGger:EDGE:SOURce DIGital7` |  | yes |
| `Set_Edge_Source_DIGital8` | `TRIGger:EDGE:SOURce DIGital8` |  | yes |
| `Set_Edge_Source_DIGital9` | `TRIGger:EDGE:SOURce DIGital9` |  | yes |
| `Set_Edge_Source_EXT` | `:TRIGger:EDGE:SOURce EXTernal` | none |  |
| `Set_Edge_Source_EXTernal` | `TRIGger:EDGE:SOURce EXTernal` |  | yes |
| `Set_Edge_Source_LINE` | `TRIGger:EDGE:SOURce LINE` |  | yes |
| `Set_Glitch_Width` | `TRIGger:GLITch:LESSthan <time>` | numeric |  |
| `Set_Trigger_Glitch_Level` | `:TRIGger:GLITch:LEVel <value>` | numeric | yes |
| `Set_Trigger_Glitch_Polarity` | `:TRIGger:GLITch:POLarity <value>` | enum | yes |
| `Set_Trigger_Glitch_Polarity_NEGative` | `:TRIGger:GLITch:POLarity NEGative` |  | yes |
| `Set_Trigger_Glitch_Polarity_POSitive` | `:TRIGger:GLITch:POLarity POSitive` |  | yes |
| `Set_Glitch_Condition` | `TRIGger:GLITch:QUALifier <qual>` | unknown |  |
| `Set_Trigger_Glitch_Range` | `:TRIGger:GLITch:RANGe <value>` | numeric | yes |
| `Set_Glitch_Source` | `TRIGger:GLITch:SOURce <source>` | enum |  |
| `Set_Glitch_Source_CHANnel1` | `TRIGger:GLITch:SOURce CHANnel1` |  | yes |
| `Set_Glitch_Source_CHANnel2` | `TRIGger:GLITch:SOURce CHANnel2` |  | yes |
| `Set_Glitch_Source_DIGital0` | `TRIGger:GLITch:SOURce DIGital0` |  | yes |
| `Set_Glitch_Source_DIGital1` | `TRIGger:GLITch:SOURce DIGital1` |  | yes |
| `Set_Glitch_Source_DIGital10` | `TRIGger:GLITch:SOURce DIGital10` |  | yes |
| `Set_Glitch_Source_DIGital11` | `TRIGger:GLITch:SOURce DIGital11` |  | yes |
| `Set_Glitch_Source_DIGital12` | `TRIGger:GLITch:SOURce DIGital12` |  | yes |
| `Set_Glitch_Source_DIGital13` | `TRIGger:GLITch:SOURce DIGital13` |  | yes |
| `Set_Glitch_Source_DIGital14` | `TRIGger:GLITch:SOURce DIGital14` |  | yes |
| `Set_Glitch_Source_DIGital15` | `TRIGger:GLITch:SOURce DIGital15` |  | yes |
| `Set_Glitch_Source_DIGital2` | `TRIGger:GLITch:SOURce DIGital2` |  | yes |
| `Set_Glitch_Source_DIGital3` | `TRIGger:GLITch:SOURce DIGital3` |  | yes |
| `Set_Glitch_Source_DIGital4` | `TRIGger:GLITch:SOURce DIGital4` |  | yes |
| `Set_Glitch_Source_DIGital5` | `TRIGger:GLITch:SOURce DIGital5` |  | yes |
| `Set_Glitch_Source_DIGital6` | `TRIGger:GLITch:SOURce DIGital6` |  | yes |
| `Set_Glitch_Source_DIGital7` | `TRIGger:GLITch:SOURce DIGital7` |  | yes |
| `Set_Glitch_Source_DIGital8` | `TRIGger:GLITch:SOURce DIGital8` |  | yes |
| `Set_Glitch_Source_DIGital9` | `TRIGger:GLITch:SOURce DIGital9` |  | yes |
| `Set_Trigger_Hfreject` | `:TRIGger:HFReject <value>` | unknown | yes |
| `Set_Holdoff` | `TRIGger:HOLDoff <time>` | numeric |  |
| `Set_Trigger_Iic_Pattern_Address` | `:TRIGger:IIC:PATTern:ADDRess <value>` | integer | yes |
| `Set_Trigger_Iic_Pattern_Data` | `:TRIGger:IIC:PATTern:DATA <value>` | block | yes |
| `Set_Trigger_Iic_Trigger_Qualifier` | `:TRIGger:IIC:TRIGger:QUALifier <value>` | unknown | yes |
| `Set_Trigger_Lin_Signal_Baudrate` | `:TRIGger:LIN:SIGNal:BAUDrate <value>` | unknown | yes |
| `Set_Trigger_Lin_Source` | `:TRIGger:LIN:SOURce <value>` | enum | yes |
| `Set_Trigger_Lin_Source_CHANnel1` | `:TRIGger:LIN:SOURce CHANnel1` |  | yes |
| `Set_Trigger_Lin_Source_CHANnel2` | `:TRIGger:LIN:SOURce CHANnel2` |  | yes |
| `Set_Trigger_Lin_Source_DIGital0` | `:TRIGger:LIN:SOURce DIGital0` |  | yes |
| `Set_Trigger_Lin_Source_DIGital1` | `:TRIGger:LIN:SOURce DIGital1` |  | yes |
| `Set_Trigger_Lin_Source_DIGital10` | `:TRIGger:LIN:SOURce DIGital10` |  | yes |
| `Set_Trigger_Lin_Source_DIGital11` | `:TRIGger:LIN:SOURce DIGital11` |  | yes |
| `Set_Trigger_Lin_Source_DIGital12` | `:TRIGger:LIN:SOURce DIGital12` |  | yes |
| `Set_Trigger_Lin_Source_DIGital13` | `:TRIGger:LIN:SOURce DIGital13` |  | yes |
| `Set_Trigger_Lin_Source_DIGital14` | `:TRIGger:LIN:SOURce DIGital14` |  | yes |
| `Set_Trigger_Lin_Source_DIGital15` | `:TRIGger:LIN:SOURce DIGital15` |  | yes |
| `Set_Trigger_Lin_Source_DIGital2` | `:TRIGger:LIN:SOURce DIGital2` |  | yes |
| `Set_Trigger_Lin_Source_DIGital3` | `:TRIGger:LIN:SOURce DIGital3` |  | yes |
| `Set_Trigger_Lin_Source_DIGital4` | `:TRIGger:LIN:SOURce DIGital4` |  | yes |
| `Set_Trigger_Lin_Source_DIGital5` | `:TRIGger:LIN:SOURce DIGital5` |  | yes |
| `Set_Trigger_Lin_Source_DIGital6` | `:TRIGger:LIN:SOURce DIGital6` |  | yes |
| `Set_Trigger_Lin_Source_DIGital7` | `:TRIGger:LIN:SOURce DIGital7` |  | yes |
| `Set_Trigger_Lin_Source_DIGital8` | `:TRIGger:LIN:SOURce DIGital8` |  | yes |
| `Set_Trigger_Lin_Source_DIGital9` | `:TRIGger:LIN:SOURce DIGital9` |  | yes |
| `Set_Trigger_Lin_Trigger` | `:TRIGger:LIN:TRIGger <value>` | unknown | yes |
| `Set_Trigger_Mode` | `:TRIGger:MODE <mode>` | enum |  |
| `Set_Trigger_Mode_CAN` | `:TRIGger:MODE CAN` |  | yes |
| `Set_Trigger_Mode_DURation` | `:TRIGger:MODE DURation` |  | yes |
| `Set_Trigger_Mode_EDGE` | `:TRIGger:MODE EDGE` |  | yes |
| `Set_Trigger_Mode_GLITch` | `:TRIGger:MODE GLITch` |  | yes |
| `Set_Trigger_Mode_IIC` | `:TRIGger:MODE IIC` |  | yes |
| `Set_Trigger_Mode_LIN` | `:TRIGger:MODE LIN` |  | yes |
| `Set_Trigger_Mode_PATTern` | `:TRIGger:MODE PATTern` |  | yes |
| `Set_Trigger_Mode_SEQuence` | `:TRIGger:MODE SEQuence` |  | yes |
| `Set_Trigger_Mode_SPI` | `:TRIGger:MODE SPI` |  | yes |
| `Set_Trigger_Mode_TV` | `:TRIGger:MODE TV` |  | yes |
| `Set_Trigger_Mode_USB` | `:TRIGger:MODE USB` |  | yes |
| `Set_Trigger_Nreject` | `:TRIGger:NREJect <value>` | bool | yes |
| `Set_Trigger_Nreject_OFF` | `:TRIGger:NREJect OFF` |  | yes |
| `Set_Trigger_Nreject_ON` | `:TRIGger:NREJect ON` |  | yes |
| `Set_Trigger_Pattern` | `:TRIGger:PATTern <value>` | unknown | yes |
| `Set_Trigger_Sequence_Count` | `:TRIGger:SEQuence:COUNt <value>` | integer | yes |
| `Set_Trigger_Sequence_Find` | `:TRIGGER:SEQuence:FIND <value>` | unknown | yes |
| `Set_Trigger_Sequence_Reset` | `:TRIGGER:SEQuence:RESet <value>` | unknown | yes |
| `Set_Trigger_Sequence_Timebase` | `:TRIGGER:SEQuence:TIMer <value>` | numeric | yes |
| `Set_Trigger_Sequence_Trigger` | `:TRIGGER:SEQuence:TRIGger <value>` | unknown | yes |
| `Set_Trigger_Spi_Clock_Slope` | `:TRIGger:SPI:CLOCk:SLOPe <value>` | enum | yes |
| `Set_Trigger_Spi_Clock_Slope_NEGative` | `:TRIGger:SPI:CLOCk:SLOPe NEGative` |  | yes |
| `Set_Trigger_Spi_Clock_Slope_POSitive` | `:TRIGger:SPI:CLOCk:SLOPe POSitive` |  | yes |
| `Set_Trigger_Spi_Clock_Timebase` | `:TRIGger:SPI:CLOCk:TIMeout <value>` | numeric | yes |
| `Set_Trigger_Spi_Frame` | `:TRIGger:SPI:FRAMing <value>` | unknown | yes |
| `Set_Trigger_Spi_Pattern_Data` | `:TRIGger:SPI:PATTern:DATA <value>` | block | yes |
| `Set_Trigger_Spi_Pattern_Width` | `TRIGger:SPI:PATTern:WIDth <value>` | numeric | yes |
| `Set_Trigger_Spi_Source_Clock` | `:TRIGger:SPI:SOURce:CLOCk <value>` | unknown | yes |
| `Set_Trigger_Spi_Source_Data` | `:TRIGger:SPI:SOURce:DATA <value>` | block | yes |
| `Set_Trigger_Spi_Source_Frame` | `:TRIGger:SPI:SOURce:FRAMe <value>` | unknown | yes |
| `Set_Trigger_Sweep` | `:TRIGger:SWEep <sweep>` | enum |  |
| `Set_Trigger_Sweep_AUTO` | `:TRIGger:SWEep AUTO` |  | yes |
| `Set_Trigger_Sweep_NORMal` | `:TRIGger:SWEep NORMal` |  | yes |
| `Set_Trigger_Tv_Line` | `:TRIGger:TV:LINE <value>` | unknown | yes |
| `Set_Trigger_Tv_Mode` | `TRIGger:TV:MODE <value>` | enum | yes |
| `Set_Trigger_Tv_Mode_ALLFields` | `TRIGger:TV:MODE ALLFields` |  | yes |
| `Set_Trigger_Tv_Mode_ALLLines` | `TRIGger:TV:MODE ALLLines` |  | yes |
| `Set_Trigger_Tv_Mode_F1` | `TRIGger:TV:MODE F1` |  | yes |
| `Set_Trigger_Tv_Mode_F2` | `TRIGger:TV:MODE F2` |  | yes |
| `Set_Trigger_Tv_Mode_LINE` | `TRIGger:TV:MODE LINE` |  | yes |
| `Set_Trigger_Tv_Mode_LINEAlt` | `TRIGger:TV:MODE LINEAlt` |  | yes |
| `Set_Trigger_Tv_Mode_LINEF1` | `TRIGger:TV:MODE LINEF1` |  | yes |
| `Set_Trigger_Tv_Mode_LINEF2` | `TRIGger:TV:MODE LINEF2` |  | yes |
| `Set_Trigger_Tv_Mode_LINEVert` | `TRIGger:TV:MODE LINEVert` |  | yes |
| `Set_Trigger_Tv_Mode_VERTical` | `TRIGger:TV:MODE VERTical` |  | yes |
| `Set_Trigger_Tv_Polarity` | `:TRIGger:TV:POLarity <value>` | enum | yes |
| `Set_Trigger_Tv_Polarity_NEGative` | `:TRIGger:TV:POLarity NEGative` |  | yes |
| `Set_Trigger_Tv_Polarity_POSitive` | `:TRIGger:TV:POLarity POSitive` |  | yes |
| `Set_Trigger_Tv_Source` | `:TRIGger:TV:SOURce <value>` | enum | yes |
| `Set_Trigger_Tv_Source_CHANnel1` | `:TRIGger:TV:SOURce CHANnel1` |  | yes |
| `Set_Trigger_Tv_Source_CHANnel2` | `:TRIGger:TV:SOURce CHANnel2` |  | yes |
| `Set_Trigger_Tv_Standard` | `:TRIGger:TV:STANdard <value>` | unknown | yes |
| `Set_Trigger_Usb_Source_Dminus` | `:TRIGger:USB:SOURce:DMINus <value>` | unknown | yes |
| `Set_Trigger_Usb_Source_Dplus` | `:TRIGger:USB:SOURce:DPLus <value>` | unknown | yes |
| `Set_Trigger_Usb_Speed` | `:TRIGger:USB:SPEed <value>` | numeric | yes |
| `Set_Trigger_Usb_Trigger` | `:TRIGger:USB:TRIGer <value>` | unknown | yes |
| `Set_Byte_Order` | `WAVeform:BYTeorder <order>` | unknown |  |
| `Set_Waveform_Format` | `:WAVeform:FORMat <format>` | enum |  |
| `Set_Waveform_Format_ASCii` | `:WAVeform:FORMat ASCii` |  | yes |
| `Set_Waveform_Format_BYTE` | `:WAVeform:FORMat BYTE` |  | yes |
| `Set_Waveform_Format_WORD` | `:WAVeform:FORMat WORD` |  | yes |
| `Set_Waveform_Points` | `WAVeform:POINts <points>` | integer |  |
| `Set_Waveform_Source` | `:WAVeform:SOURce <source>` | enum |  |
| `Set_Waveform_Source_CHANnel1` | `:WAVeform:SOURce CHANnel1` |  | yes |
| `Set_Waveform_Source_CHANnel2` | `:WAVeform:SOURce CHANnel2` |  | yes |
| `Set_Waveform_Source_FUNCtion` | `:WAVeform:SOURce FUNCtion` |  | yes |
| `Set_Waveform_Source_POD1` | `:WAVeform:SOURce POD1` |  | yes |
| `Set_Waveform_Source_POD2` | `:WAVeform:SOURce POD2` |  | yes |
| `Set_Unsigned` | `WAVeform:UNSigned <state>` | bool |  |
| `Set_Unsigned_OFF` | `WAVeform:UNSigned OFF` |  | yes |
| `Set_Unsigned_ON` | `WAVeform:UNSigned ON` |  | yes |
| `Set_Waveform_View` | `:WAVeform:VIEW <value>` | unknown | yes |

### do (106)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Do_Clear_Status` | `*CLS` |  |  |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Do_Trg` | `*TRG` |  | yes |
| `Do_Wai` | `*WAI` |  | yes |
| `Auto_Scale` | `:AUToscale` |  |  |
| `Autoscale` | `AUToscale` |  |  |
| `Do_Autoscale` | `:AUToscale` |  |  |
| `Do_Channel_Bwlimit` | `:CHANNEL1:BWLIMIT` |  | yes |
| `Do_CH1_OFF` | `:CHANnel1:DISPlay OFF` |  |  |
| `Do_CH1_ON` | `:CHANnel1:DISPlay ON` |  |  |
| `Do_Channel_Offset` | `:CHANNEL1:OFFSET` |  | yes |
| `Do_Channel_Probe` | `:CHANNEL1:PROBE` |  | yes |
| `Do_CH2_OFF` | `:CHANnel2:DISPlay OFF` |  |  |
| `Do_CH2_ON` | `:CHANnel2:DISPlay ON` |  |  |
| `Do_Channel_Skew` | `CHANnel2:SKEW` |  | yes |
| `Do_Channel_Activity` | `CHANnel:ACTivity` |  | yes |
| `Do_Channel_Math` | `CHANnel:MATH` |  | yes |
| `Do_Channel_Threshold` | `CHANnel:THReshold` |  | yes |
| `Digitize_Channel` | `DIGitize <chan>` |  |  |
| `Do_Clear_Display` | `:DISPlay:CLEar` |  |  |
| `Do_Display_Column` | `DISPlay:COLumn` |  | yes |
| `Do_Display_Connect` | `DISPlay:CONNect` |  | yes |
| `Do_Display_Grid` | `DISPlay:GRID` |  | yes |
| `Do_Display_Invert` | `DISPlay:INVerse` |  | yes |
| `Do_Display_Line` | `:DISPlay:LINE` |  | yes |
| `Do_Display_Order` | `DISPlay:ORDer` |  | yes |
| `Do_Display_Pixel` | `DISPlay:PIXel` |  | yes |
| `Do_Display_Position` | `DISPlay:POSition` |  | yes |
| `Do_Display_Row` | `DISPlay:ROW` |  | yes |
| `Do_Display_Text` | `DISPlay:TEXT` |  | yes |
| `Do_External_Input` | `EXTernal:INPut` |  | yes |
| `Do_External_Pmode` | `EXTernal:PMODe` |  | yes |
| `Do_External_Protection_Clear` | `:EXTernal:PROTection:CLEAR` |  | yes |
| `Do_Math_OFF` | `:FUNCtion:DISPlay OFF` |  |  |
| `Do_Math_ON` | `:FUNCtion:DISPlay ON` |  |  |
| `Do_Function_Move` | `FUNCtion:MOVE` |  | yes |
| `Do_Function_Peaks` | `FUNCtion:PEAKs` |  | yes |
| `Set_Source_CH1` | `:FUNCtion:SOURce CHANnel1` |  |  |
| `Set_Source_CH2` | `:FUNCtion:SOURce CHANnel2` |  |  |
| `Do_Function_View` | `FUNCtion:VIEW` |  | yes |
| `Do_Hardcopy_Address` | `HARDcopy:ADDRess` |  | yes |
| `Do_Hardcopy_Destination` | `:HARDcopy:DESTination` |  | yes |
| `Do_Hardcopy_Device` | `HARDcopy:DEVice` |  | yes |
| `Do_Marker_Tdelta` | `MARKer:TDELta` |  | yes |
| `Do_Marker_Vdelta` | `MARKer:VDELta` |  | yes |
| `Do_Measure_Clear` | `MEASure:CLEar` |  | yes |
| `Do_Measure_Lower` | `MEASure:LOWer` |  | yes |
| `Do_Measure_Risetime` | `:MEASure:RISetime` |  | yes |
| `Do_Measure_Scratch` | `MEASure:SCRatch` |  | yes |
| `Do_Measure_Tdelta` | `MEASure:TDELta` |  | yes |
| `Do_Measure_Threshold` | `MEASure:THResholds` |  | yes |
| `Do_Measure_Tmax` | `MEASure:TMAX` |  | yes |
| `Do_Measure_Tmin` | `MEASure:TMIN` |  | yes |
| `Do_Measure_Tstart` | `MEASure:TSTArt` |  | yes |
| `Do_Measure_Tstop` | `MEASure:TSTOp` |  | yes |
| `Do_Measure_Tvolt` | `MEASure:TVOLt` |  | yes |
| `Do_Measure_Upper` | `MEASure:UPPer` |  | yes |
| `Do_Measure_Vdelta` | `MEASure:VDELta` |  | yes |
| `Do_Measure_Vstart` | `MEASure:VSTArt` |  | yes |
| `Do_Measure_Vstop` | `MEASure:VSTOp` |  | yes |
| `Do_Protection_Clear` | `:PROTection:CLEAR` |  | yes |
| `Do_Run` | `:RUN` |  |  |
| `Run` | `:RUN` |  |  |
| `Do_Single` | `:SINGle` |  |  |
| `Single` | `:SINGle` |  |  |
| `Do_Stop` | `:STOP` |  |  |
| `Stop` | `:STOP` |  |  |
| `Do_System_Key` | `SYSTem:KEY` |  | yes |
| `Do_Timebase_Delay` | `TIM:DEL` |  | yes |
| `Do_Timebase_Window` | `TIMebase:WINDow` |  | yes |
| `Do_Trigger_Advanced` | `TRIGger:ADVanced` |  | yes |
| `Do_Trigger_Can` | `TRIGger:CAN` |  | yes |
| `Do_Trigger_Can_Pattern` | `TRIGger:CAN:PATTern` |  | yes |
| `Do_Trigger_Can_Signal` | `TRIGger:CAN:SIGNal` |  | yes |
| `Do_Trigger_Duration` | `TRIGger:DURation` |  | yes |
| `Do_Trigger_Duration_Greaterthan` | `:TRIGGER:DURation:GREaterthan` |  | yes |
| `Do_Trigger_Duration_Lessthan` | `:TRIGGER:DURation:LESSthan` |  | yes |
| `Do_Trigger_Edge` | `TRIGger:EDGE` |  | yes |
| `Force_Trigger` | `:TRIGger:FORCe` |  | yes |
| `Do_Trigger_Glitch` | `TRIGger:GLITch` |  | yes |
| `Do_Trigger_Glitch_Greaterthan` | `:TRIGGER:GLITch:GREaterthan` |  | yes |
| `Do_Trigger_Glitch_Lessthan` | `:TRIGGER:GLITch:LESSthan` |  | yes |
| `Do_Trigger_Iic` | `:TRIGger:IIC` |  | yes |
| `Do_Trigger_Iic_Pattern` | `TRIGger:IIC:PATTern` |  | yes |
| `Do_Trigger_Iic_Source` | `:TRIGger:IIC:SOURce` |  | yes |
| `Do_Trigger_Iic_Trigger` | `TRIGger:IIC:TRIGger` |  | yes |
| `Do_Trigger_Level` | `:TRIGGER:LEVEL` |  | yes |
| `Do_Trigger_Lin` | `TRIGger:LIN` |  | yes |
| `Do_Trigger_Lin_Signal` | `TRIGger:LIN:SIGNal` |  | yes |
| `Do_Trigger_Sequence` | `TRIGger:SEQuence` |  | yes |
| `Do_Trigger_Sequence_Edge` | `:TRIGger:SEQuence:EDGE` |  | yes |
| `Do_Trigger_Sequence_Pattern` | `:TRIGger:SEQuence:PATTern` |  | yes |
| `Do_Trigger_Slope` | `:TRIGGER:SLOPE` |  | yes |
| `Do_Trigger_Spi` | `:TRIGger:SPI` |  | yes |
| `Do_Trigger_Spi_Clock` | `TRIGger:SPI:CLOCk` |  | yes |
| `Do_Trigger_Spi_Pattern` | `TRIGger:SPI:PATTERN` |  | yes |
| `Do_Trigger_Spi_Source` | `TRIGger:SPI:SOURce` |  | yes |
| `Do_Trigger_Threshold` | `TRIGger:THReshold` |  | yes |
| `Do_Trigger_Tv` | `TRIGger:TV` |  | yes |
| `Do_Trigger_Tv_Field` | `TRIGger:TV:FIELd` |  | yes |
| `Do_Trigger_Tv_Tvhfrej` | `TRIGger:TV:TVHFrej` |  | yes |
| `Do_Trigger_Tv_Tvmode` | `TRIGger:TV:TVMode` |  | yes |
| `Do_Trigger_Tv_Vir` | `TRIGger:TV:VIR` |  | yes |
| `Do_Trigger_Usb` | `TRIGger:USB` |  | yes |
| `Do_Trigger_Usb_Source` | `TRIGger:USB:SOURce` |  | yes |

### rig (1)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Setup_Trigger_Edge` | `:TRIGger:EDGE:SOURce <source>;:TRIGger:EDGE:SLOPe <slope>;:TRIGger:EDGE:LEVel <level>` | enum | yes |

### nab (171)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  |  |
| `Get_Lrn` | `*LRN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Opt` | `*OPT?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Acquire_Complete` | `:ACQuire:COMPlete?` |  | yes |
| `Get_Acquire_Count` | `:ACQuire:COUNT?` |  | yes |
| `Get_Acquire_Mode` | `:ACQuire:MODE?` |  | yes |
| `Get_Acquire_Points` | `:ACQuire:POINts?` |  | yes |
| `Get_Sample_Rate` | `ACQuire:SRATe?` |  |  |
| `Get_Calibrate_Date` | `:CALibrate:DATE?` |  | yes |
| `Get_Calibrate_Label` | `:CALibrate:LABel?` |  | yes |
| `Get_Calibrate_Switch` | `:CALibrate:SWITch?` |  | yes |
| `Get_Calibrate_Time` | `:CALibrate:TIME?` |  | yes |
| `Get_Channel_Coupling` | `:CHANNEL1:COUPLING?` |  | yes |
| `channel_settings_1` | `:CHANnel1:DISPlay?;:CHANnel1:SCALe?;:CHANnel1:OFFSet?` |  | yes |
| `Get_Channel_Range` | `:CHANNEL1:RANGE?` |  | yes |
| `channel_settings_2` | `:CHANnel2:DISPlay?;:CHANnel2:SCALe?;:CHANnel2:OFFSet?` |  | yes |
| `Get_Probe_Skew` | `:CHANnel<n>:PROBe:SKEW?` |  | yes |
| `Get_Display_Data` | `:DISPlay:DATA?` |  | yes |
| `Get_Display_Label` | `:DISPlay:LABel?` |  | yes |
| `Get_Display_Persistence` | `:DISPlay:PERSistence?` |  | yes |
| `Get_Display_Source` | `:DISPlay:SOURce?` |  | yes |
| `Get_Display_Vectors` | `:DISPlay:VECTors?` |  | yes |
| `Get_External_Bwlimit` | `:EXTernal:BWLimit?` |  | yes |
| `Get_External_Impedance` | `:EXTernal:IMPedance?` |  | yes |
| `Get_External_Probe` | `:EXTernal:PROBe?` |  | yes |
| `Get_External_Protection` | `:EXTernal:PROTection?` |  | yes |
| `Get_External_Range` | `:EXTernal:RANGe?` |  | yes |
| `Get_External_Units` | `:EXTernal:UNITs?` |  | yes |
| `Get_Function_Center` | `:FUNCtion:CENTer?` |  | yes |
| `Get_Function_Display` | `:FUNCtion:DISPlay?` |  | yes |
| `math_settings` | `:FUNCtion:DISPlay?;:FUNCtion:OPERation?;:FUNCtion:RANGe?;:FUNCtion:OFFSet?` |  | yes |
| `Get_Function_Offset` | `:FUNCtion:OFFSet?` |  | yes |
| `Get_Function_Operation` | `:FUNCtion:OPERation?` |  | yes |
| `Get_Function_Range` | `:FUNCtion:RANGe?` |  | yes |
| `Get_Function_Reference` | `:FUNCtion:REFerence?` |  | yes |
| `Get_Function_Source` | `:FUNCtion:SOURce?` |  | yes |
| `Get_Function_Span` | `:FUNCtion:SPAN?` |  | yes |
| `Get_Function_Window` | `:FUNCtion:WINDow?` |  | yes |
| `Get_Hardcopy_Factors` | `:HARDcopy:FACTors?` |  | yes |
| `Get_Hardcopy_Ffeed` | `:HARDcopy:FFEed?` |  | yes |
| `Get_Hardcopy_Format` | `:HARDcopy:FORMat?` |  | yes |
| `Get_Hardcopy_Grayscale` | `:HARDcopy:GRAYscale?` |  | yes |
| `Get_Marker_Mode` | `:MARKer:MODE?` |  | yes |
| `Get_Marker_Xdelta` | `:MARKer:XDELta?` |  | yes |
| `Get_X_Delta` | `MARKer:XDELta?` |  |  |
| `Get_Y_Delta` | `MARKer:YDELta?` |  |  |
| `Get_Measure_Count` | `MEASure:COUNter?` |  | yes |
| `Get_Measure_Delay` | `:MEASure:DELay?` |  | yes |
| `Get_Measure_Falltime` | `:MEASure:FALLtime?` |  | yes |
| `Get_Measure_Nwidth` | `:MEASure:NWIDth?` |  | yes |
| `Get_Measure_Overshoot` | `:MEASure:OVERshoot?` |  | yes |
| `Get_Measure_Phase` | `:MEASure:PHASe?` |  | yes |
| `Get_Measure_Preshoot` | `:MEASure:PREShoot?` |  | yes |
| `Get_Measure_Pwidth` | `:MEASure:PWIDth?` |  | yes |
| `Get_Measure_Risetime` | `:MEASURE:RISETIME?` |  | yes |
| `Get_Measure_Show` | `:MEASure:SHOW?` |  | yes |
| `Get_Time_Stats_CH1` | `:MEASure:SOURce <source>;:MEASure:FREQuency?;:MEASure:PERiod?;:MEASure:DUTYcycle?;:MEASure:RISetime?` | enum |  |
| `Get_Time_Stats_CH2` | `:MEASure:SOURce <source>;:MEASure:FREQuency?;:MEASure:PERiod?;:MEASure:DUTYcycle?;:MEASure:RISetime?` | enum |  |
| `Get_Voltage_Stats_CH1` | `:MEASure:SOURce <source>;:MEASure:VPP?;:MEASure:VRMS?;:MEASure:VMAX?;:MEASure:VMIN?` | enum |  |
| `Get_Voltage_Stats_CH2` | `:MEASure:SOURce <source>;:MEASure:VPP?;:MEASure:VRMS?;:MEASure:VMAX?;:MEASure:VMIN?` | enum |  |
| `measure_1` | `:MEASure:SOURce CHANnel1;:MEASure:VPP?;:MEASure:VRMS?;:MEASure:FREQuency?` |  | yes |
| `measure_2` | `:MEASure:SOURce CHANnel2;:MEASure:VPP?;:MEASure:VRMS?;:MEASure:FREQuency?` |  | yes |
| `Get_Math_Statistics` | `:MEASure:SOURce FUNCtion;:MEASure:VPP?;:MEASure:VMAX?;:MEASure:VMIN?;:MEASure:VAVerage?` |  |  |
| `Get_Measure_Source` | `:MEASure:SOURce?` |  | yes |
| `Get_Measure_Tedge` | `:MEASure:TEDGe?` |  | yes |
| `Get_Measure_Tvalue` | `:MEASure:TVALue?` |  | yes |
| `Get_Measure_Vamplitude` | `:MEASure:VAMPlitude?` |  | yes |
| `Get_Measure_Vbase` | `:MEASure:VBASe?` |  | yes |
| `Get_Measure_Vtime` | `:MEASure:VTIMe?` |  | yes |
| `Get_Measure_Vtop` | `:MEASure:VTOP?` |  | yes |
| `Get_Measure_Xmax` | `:MEASure:XMAX?` |  | yes |
| `Get_Measure_Xmin` | `:MEASure:XMIN?` |  | yes |
| `Get_System_Date` | `:SYSTem:DATE?` |  | yes |
| `Get_Error` | `SYSTem:ERRor?` |  |  |
| `Read_Error` | `:SYSTem:ERRor?` |  |  |
| `Get_System_Lock` | `:SYSTem:LOCK?` |  | yes |
| `Get_Setup` | `SYSTem:SETup?` |  |  |
| `Get_System_Time` | `:SYSTem:TIME?` |  | yes |
| `Get_Timebase_Mode` | `:TIMebase:MODE?` |  | yes |
| `Get_Timebase_Position` | `:TIMebase:POSition?` |  | yes |
| `Get_Timebase_Range` | `:TIMebase:RANGe?` |  | yes |
| `Get_Timebase_Reference` | `:TIMebase:REFerence?` |  | yes |
| `Get_Timebase_Scale` | `:TIMebase:SCALe?` |  | yes |
| `timebase_settings` | `:TIMebase:SCALe?;:TIMebase:POSition?` |  | yes |
| `Get_Timebase_Window_Position` | `:TIMebase:WINDow:POSition?` |  | yes |
| `Get_Timebase_Window_Range` | `:TIMebase:WINDow:RANGe?` |  | yes |
| `Get_Timebase_Window_Scale` | `:TIMebase:WINDow:SCALe?` |  | yes |
| `Get_Trigger_Can_Acknowledge` | `:TRIGger:CAN:ACKNowledge?` |  | yes |
| `Get_Trigger_Can_Pattern_Data` | `:TRIGger:CAN:PATTern:DATA?` |  | yes |
| `Get_Trigger_Can_Pattern_Id_Mode` | `:TRIGger:CAN:PATTern:ID:MODE?` |  | yes |
| `Get_Trigger_Can_Pattern_Id` | `:TRIGger:CAN:PATTern:ID?` |  | yes |
| `Get_Trigger_Can_Samplepoint` | `:TRIGger:CAN:SAMPlepoint?` |  | yes |
| `Get_Trigger_Can_Signal_Baudrate` | `:TRIGger:CAN:SIGNal:BAUDrate?` |  | yes |
| `Get_Trigger_Can_Source` | `:TRIGger:CAN:SOURce?` |  | yes |
| `Get_Trigger_Can_Trigger` | `:TRIGger:CAN:TRIGger?` |  | yes |
| `Get_Trigger_Coupling` | `:TRIGger:COUPling?` |  | yes |
| `Get_Trigger_Duration_Greaterthan` | `:TRIGger:DURation:GREaterthan?` |  | yes |
| `Get_Trigger_Duration_Lessthan` | `:TRIGger:DURation:LESSthan?` |  | yes |
| `Get_Trigger_Duration_Pattern` | `:TRIGger:DURation:PATTern?` |  | yes |
| `Get_Trigger_Duration_Qualifier` | `:TRIGger:DURation:QUALifier?` |  | yes |
| `Get_Trigger_Duration_Range` | `:TRIGger:DURation:RANGe?` |  | yes |
| `Get_Trigger_Edge_Level` | `:TRIGger:EDGE:LEVel?` |  | yes |
| `Get_Trigger_Edge_Slope` | `:TRIGger:EDGE:SLOPe?` |  | yes |
| `Get_Trigger_Edge_Source` | `:TRIGger:EDGE:SOURce?` |  | yes |
| `Get_Trigger_Glitch_Greaterthan` | `:TRIGger:GLITch:GREaterthan?` |  | yes |
| `Get_Trigger_Glitch_Lessthan` | `:TRIGger:GLITch:LESSthan?` |  | yes |
| `Get_Trigger_Glitch_Level` | `:TRIGger:GLITch:LEVel?` |  | yes |
| `Get_Trigger_Glitch_Polarity` | `:TRIGger:GLITch:POLarity?` |  | yes |
| `Get_Trigger_Glitch_Qualifier` | `:TRIGger:GLITch:QUALifier?` |  | yes |
| `Get_Trigger_Glitch_Range` | `:TRIGger:GLITch:RANGe?` |  | yes |
| `Get_Trigger_Glitch_Source` | `:TRIGger:GLITch:SOURce?` |  | yes |
| `Get_Trigger_Hfreject` | `:TRIGger:HFReject?` |  | yes |
| `Get_Trigger_Holdoff` | `:TRIGger:HOLDoff?` |  | yes |
| `Get_Trigger_Iic_Pattern_Address` | `:TRIGger:IIC:PATTern:ADDRess?` |  | yes |
| `Get_Trigger_Iic_Pattern_Data` | `:TRIGger:IIC:PATTern:DATA?` |  | yes |
| `Get_Trigger_Iic_Trigger_Qualifier` | `:TRIGger:IIC:TRIGger:QUALifer?` |  | yes |
| `Get_Trigger_Lin_Signal_Baudrate` | `:TRIGger:LIN:SIGNal:BAUDrate?` |  | yes |
| `Get_Trigger_Lin_Source` | `:TRIGger:LIN:SOURce?` |  | yes |
| `Get_Trigger_Lin_Trigger` | `:TRIGger:LIN:TRIGger?` |  | yes |
| `Get_Trigger_Mode` | `:TRIGger:MODE?` |  | yes |
| `trigger_settings` | `:TRIGger:MODE?;:TRIGger:EDGE:LEVel?;:TRIGger:EDGE:SOURce?` |  |  |
| `Get_Trigger_Nreject` | `:TRIGger:NREJect?` |  | yes |
| `Get_Trigger_Pattern` | `:TRIGger:PATTern?` |  | yes |
| `Get_Trigger_Reject` | `:TRIGger:REJect?` |  | yes |
| `Get_Trigger_Sequence_Count` | `:TRIGger:SEQuence:COUNt?` |  | yes |
| `Get_Trigger_Sequence_Find` | `:TRIGGER:SEQuence:FIND?` |  | yes |
| `Get_Trigger_Sequence_Reset` | `:TRIGGER:SEQuence:RESet?` |  | yes |
| `Get_Trigger_Sequence_Timebase` | `:TRIGGER:SEQuence:TIMer?` |  | yes |
| `Get_Trigger_Sequence_Trigger` | `:TRIGGER:SEQuence:TRIGger?` |  | yes |
| `Get_Trigger_Spi_Clock_Slope` | `:TRIGger:SPI:CLOCk:SLOPe?` |  | yes |
| `Get_Trigger_Spi_Clock_Timebase` | `:TRIGger:SPI:CLOCk:TIMeout?` |  | yes |
| `Get_Trigger_Spi_Frame` | `:TRIGger:SPI:FRAMing?` |  | yes |
| `Get_Trigger_Spi_Pattern_Data` | `:TRIGger:SPI:PATTern:DATA?` |  | yes |
| `Get_Trigger_Spi_Pattern_Width` | `:TRIGger:SPI:PATTern:WIDth?` |  | yes |
| `Get_Trigger_Spi_Source_Clock` | `:TRIGger:SPI:SOURce:CLOCk?` |  | yes |
| `Get_Trigger_Spi_Source_Data` | `:TRIGger:SPI:SOURce:DATA?` |  | yes |
| `Get_Trigger_Spi_Source_Frame` | `:TRIGger:SPI:SOURce:FRAMe?` |  | yes |
| `Get_Trigger_Sweep` | `:TRIGger:SWEep?` |  | yes |
| `Get_Trigger_Tv_Line` | `:TRIGger:TV:LINE?` |  | yes |
| `Get_Trigger_Tv_Mode` | `:TRIGger:TV:MODE?` |  | yes |
| `Get_Trigger_Tv_Polarity` | `:TRIGger:TV:POLarity?` |  | yes |
| `Get_Trigger_Tv_Source` | `:TRIGger:TV:SOURce?` |  | yes |
| `Get_Trigger_Tv_Standard` | `:TRIGger:TV:STANdard?` |  | yes |
| `Get_Trigger_Tv_Tvmode` | `:TRIGger:TV:TVMODE?` |  | yes |
| `Get_Trigger_Usb_Source_Dminus` | `:TRIGger:USB:SOURce:DMINus?` |  | yes |
| `Get_Trigger_Usb_Source_Dplus` | `:TRIGger:USB:SOURce:DPLus?` |  | yes |
| `Get_Trigger_Usb_Speed` | `:TRIGger:USB:SPEed?` |  | yes |
| `Get_Trigger_Usb_Trigger` | `:TRIGger:USB:TRIGger?` |  | yes |
| `Get_Waveform_Byteorder` | `:WAVeform:BYTeorder?` |  | yes |
| `Get_Waveform_Count` | `:WAVeform:COUNt?` |  | yes |
| `Get_Waveform_Data` | `:WAVeform:DATA?` |  |  |
| `Get_Waveform_Format` | `:WAVeform:FORMat?` |  | yes |
| `Get_Waveform_Points` | `:WAVeform:POINts?` |  | yes |
| `Get_Preamble` | `WAVeform:PREamble?` |  |  |
| `waveform_1` | `:WAVeform:SOURce CHANnel1;:WAVeform:FORMat ASCii;:WAVeform:POINts 1000;:WAVeform:DATA?;:WAVeform:XORigin?;:WAVeform:XINCrement?` |  | yes |
| `waveform_2` | `:WAVeform:SOURce CHANnel2;:WAVeform:FORMat ASCii;:WAVeform:POINts 1000;:WAVeform:DATA?;:WAVeform:XORigin?;:WAVeform:XINCrement?` |  | yes |
| `Get_Waveform_Source` | `:WAVeform:SOURce?` |  | yes |
| `Get_Waveform_Unsigned` | `:WAVeform:UNSigned?` |  | yes |
| `Get_Waveform_View` | `:WAVeform:VIEW?` |  | yes |
| `Get_Waveform_Xincrement` | `:WAVeform:XINCrement?` |  | yes |
| `Get_Waveform_Xorigin` | `:WAVeform:XORigin?` |  | yes |
| `Get_Waveform_Xreference` | `:WAVeform:XREFerence?` |  | yes |
| `Get_Waveform_Yincrement` | `:WAVeform:YINCrement?` |  | yes |
| `Get_Waveform_Yorigin` | `:WAVeform:YORigin?` |  | yes |
| `Get_Waveform_Yreference` | `:WAVeform:YREFerence?` |  | yes |

## `DS1104Z/DS1104Z.komand` — DS1104Z


### set (1364)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Acquire_Averages` | `:ACQuire:AVERages <value>` | integer | yes |
| `Set_Acquire_Mdepth` | `:ACQuire:MDEPth <value>` | unknown | yes |
| `CH1_BWLimit_20M` | `:CHANnel1:BWLimit 20M` |  | yes |
| `CH1_BWLimit` | `:CHANnel1:BWLimit <limit>` | enum |  |
| `CH1_BWLimit_OFF` | `:CHANnel1:BWLimit OFF` |  | yes |
| `CH1_Coupling` | `:CHANnel1:COUPling <coupling>` | enum |  |
| `CH1_Coupling_AC` | `:CHANnel1:COUPling AC` |  | yes |
| `CH1_Coupling_DC` | `:CHANnel1:COUPling DC` |  | yes |
| `CH1_Coupling_GND` | `:CHANnel1:COUPling GND` |  | yes |
| `Set_Channel_Invert` | `:CHANnel1:INVert <value>` | bool | yes |
| `Set_Channel_Invert_OFF` | `:CHANnel1:INVert OFF` |  | yes |
| `Set_Channel_Invert_ON` | `:CHANnel1:INVert ON` |  | yes |
| `CH1_Offset` | `:CHANnel1:OFFSet <offset>` | numeric |  |
| `CH1_Probe_1` | `:CHANnel1:PROBe 1` |  | yes |
| `CH1_Probe_10` | `:CHANnel1:PROBe 10` |  | yes |
| `CH1_Probe_100` | `:CHANnel1:PROBe 100` |  | yes |
| `CH1_Probe_1000` | `:CHANnel1:PROBe 1000` |  | yes |
| `CH1_Probe_2` | `:CHANnel1:PROBe 2` |  | yes |
| `CH1_Probe_20` | `:CHANnel1:PROBe 20` |  | yes |
| `CH1_Probe_200` | `:CHANnel1:PROBe 200` |  | yes |
| `CH1_Probe_5` | `:CHANnel1:PROBe 5` |  | yes |
| `CH1_Probe_50` | `:CHANnel1:PROBe 50` |  | yes |
| `CH1_Probe_500` | `:CHANnel1:PROBe 500` |  | yes |
| `CH1_Probe` | `:CHANnel1:PROBe <atten>` | enum |  |
| `Set_Channel_Range` | `:CHANnel1:RANGe <value>` | numeric | yes |
| `CH1_Scale` | `:CHANnel1:SCALe <scale>` | numeric |  |
| `Set_Channel_Tcalibrate` | `:CHANnel1:TCAL <value>` | numeric | yes |
| `Set_Channel_Vernier` | `:CHANnel1:VERNier <value>` | bool | yes |
| `Set_Channel_Vernier_OFF` | `:CHANnel1:VERNier OFF` |  | yes |
| `Set_Channel_Vernier_ON` | `:CHANnel1:VERNier ON` |  | yes |
| `CH2_BWLimit_20M` | `:CHANnel2:BWLimit 20M` |  | yes |
| `CH2_BWLimit` | `:CHANnel2:BWLimit <limit>` | enum |  |
| `CH2_BWLimit_OFF` | `:CHANnel2:BWLimit OFF` |  | yes |
| `CH2_Coupling` | `:CHANnel2:COUPling <coupling>` | enum |  |
| `CH2_Coupling_AC` | `:CHANnel2:COUPling AC` |  | yes |
| `CH2_Coupling_DC` | `:CHANnel2:COUPling DC` |  | yes |
| `CH2_Coupling_GND` | `:CHANnel2:COUPling GND` |  | yes |
| `CH2_Offset` | `:CHANnel2:OFFSet <offset>` | numeric |  |
| `CH2_Probe_1` | `:CHANnel2:PROBe 1` |  | yes |
| `CH2_Probe_10` | `:CHANnel2:PROBe 10` |  | yes |
| `CH2_Probe_100` | `:CHANnel2:PROBe 100` |  | yes |
| `CH2_Probe_1000` | `:CHANnel2:PROBe 1000` |  | yes |
| `CH2_Probe_2` | `:CHANnel2:PROBe 2` |  | yes |
| `CH2_Probe_20` | `:CHANnel2:PROBe 20` |  | yes |
| `CH2_Probe_200` | `:CHANnel2:PROBe 200` |  | yes |
| `CH2_Probe_5` | `:CHANnel2:PROBe 5` |  | yes |
| `CH2_Probe_50` | `:CHANnel2:PROBe 50` |  | yes |
| `CH2_Probe_500` | `:CHANnel2:PROBe 500` |  | yes |
| `CH2_Probe` | `:CHANnel2:PROBe <atten>` | enum |  |
| `CH2_Scale` | `:CHANnel2:SCALe <scale>` | numeric |  |
| `CH3_BWLimit_20M` | `:CHANnel3:BWLimit 20M` |  | yes |
| `CH3_BWLimit` | `:CHANnel3:BWLimit <limit>` | enum |  |
| `CH3_BWLimit_OFF` | `:CHANnel3:BWLimit OFF` |  | yes |
| `CH3_Coupling` | `:CHANnel3:COUPling <coupling>` | enum |  |
| `CH3_Coupling_AC` | `:CHANnel3:COUPling AC` |  | yes |
| `CH3_Coupling_DC` | `:CHANnel3:COUPling DC` |  | yes |
| `CH3_Coupling_GND` | `:CHANnel3:COUPling GND` |  | yes |
| `CH3_Offset` | `:CHANnel3:OFFSet <offset>` | numeric |  |
| `CH3_Probe_1` | `:CHANnel3:PROBe 1` |  | yes |
| `CH3_Probe_10` | `:CHANnel3:PROBe 10` |  | yes |
| `CH3_Probe_100` | `:CHANnel3:PROBe 100` |  | yes |
| `CH3_Probe_1000` | `:CHANnel3:PROBe 1000` |  | yes |
| `CH3_Probe_2` | `:CHANnel3:PROBe 2` |  | yes |
| `CH3_Probe_20` | `:CHANnel3:PROBe 20` |  | yes |
| `CH3_Probe_200` | `:CHANnel3:PROBe 200` |  | yes |
| `CH3_Probe_5` | `:CHANnel3:PROBe 5` |  | yes |
| `CH3_Probe_50` | `:CHANnel3:PROBe 50` |  | yes |
| `CH3_Probe_500` | `:CHANnel3:PROBe 500` |  | yes |
| `CH3_Probe` | `:CHANnel3:PROBe <atten>` | enum |  |
| `CH3_Scale` | `:CHANnel3:SCALe <scale>` | numeric |  |
| `CH4_BWLimit_20M` | `:CHANnel4:BWLimit 20M` |  | yes |
| `CH4_BWLimit` | `:CHANnel4:BWLimit <limit>` | enum |  |
| `CH4_BWLimit_OFF` | `:CHANnel4:BWLimit OFF` |  | yes |
| `CH4_Coupling` | `:CHANnel4:COUPling <coupling>` | enum |  |
| `CH4_Coupling_AC` | `:CHANnel4:COUPling AC` |  | yes |
| `CH4_Coupling_DC` | `:CHANnel4:COUPling DC` |  | yes |
| `CH4_Coupling_GND` | `:CHANnel4:COUPling GND` |  | yes |
| `CH4_Offset` | `:CHANnel4:OFFSet <offset>` | numeric |  |
| `CH4_Probe_1` | `:CHANnel4:PROBe 1` |  | yes |
| `CH4_Probe_10` | `:CHANnel4:PROBe 10` |  | yes |
| `CH4_Probe_100` | `:CHANnel4:PROBe 100` |  | yes |
| `CH4_Probe_1000` | `:CHANnel4:PROBe 1000` |  | yes |
| `CH4_Probe_2` | `:CHANnel4:PROBe 2` |  | yes |
| `CH4_Probe_20` | `:CHANnel4:PROBe 20` |  | yes |
| `CH4_Probe_200` | `:CHANnel4:PROBe 200` |  | yes |
| `CH4_Probe_5` | `:CHANnel4:PROBe 5` |  | yes |
| `CH4_Probe_50` | `:CHANnel4:PROBe 50` |  | yes |
| `CH4_Probe_500` | `:CHANnel4:PROBe 500` |  | yes |
| `CH4_Probe` | `:CHANnel4:PROBe <atten>` | enum |  |
| `CH4_Scale` | `:CHANnel4:SCALe <scale>` | numeric |  |
| `Set_Bandwidth_Limit` | `:CHANnel<n>:BWLimit <limit>` | enum |  |
| `Set_Coupling` | `:CHANnel<n>:COUPling <coupling>` | enum |  |
| `Set_Display` | `:CHANnel<n>:DISPlay <state>` | bool |  |
| `Set_Channel_Offset` | `:CHANnel<n>:OFFSet <offset>` | numeric |  |
| `Set_Probe` | `:CHANnel<n>:PROBe <atten>` | enum |  |
| `Set_Channel_Scale` | `:CHANnel<n>:SCALe <scale>` | numeric |  |
| `Set_Units` | `:CHANnel<n>:UNITs <unit>` | enum |  |
| `Set_Cursor_Manual_Ax` | `:CURSor:MANual:AX <value>` | integer | yes |
| `Set_Cursor_Manual_Ay` | `:CURSor:MANual:AY <value>` | integer | yes |
| `Set_Cursor_Manual_Bx` | `:CURSor:MANual:BX <value>` | integer | yes |
| `Set_Cursor_Manual_By` | `:CURSor:MANual:BY <value>` | integer | yes |
| `Set_Cursor_Manual_Source` | `:CURSor:MANual:SOURce <value>` | enum | yes |
| `Set_Cursor_Manual_Source_CHAN1` | `:CURSor:MANual:SOURce CHAN1` |  | yes |
| `Set_Cursor_Manual_Source_CHAN2` | `:CURSor:MANual:SOURce CHAN2` |  | yes |
| `Set_Cursor_Manual_Source_CHAN3` | `:CURSor:MANual:SOURce CHAN3` |  | yes |
| `Set_Cursor_Manual_Source_CHAN4` | `:CURSor:MANual:SOURce CHAN4` |  | yes |
| `Set_Cursor_Manual_Source_LA` | `:CURSor:MANual:SOURce LA` |  | yes |
| `Set_Cursor_Manual_Source_MATH` | `:CURSor:MANual:SOURce MATH` |  | yes |
| `Set_Cursor_Manual_Tunit` | `:CURSor:MANual:TUNit <value>` | enum | yes |
| `Set_Cursor_Manual_Tunit_DEGR` | `:CURSor:MANual:TUNit DEGR` |  | yes |
| `Set_Cursor_Manual_Tunit_HZ` | `:CURSor:MANual:TUNit HZ` |  | yes |
| `Set_Cursor_Manual_Tunit_PERC` | `:CURSor:MANual:TUNit PERC` |  | yes |
| `Set_Cursor_Manual_Tunit_S` | `:CURSor:MANual:TUNit S` |  | yes |
| `Set_Cursor_Manual_Vunit` | `:CURSor:MANual:VUNit <value>` | enum | yes |
| `Set_Cursor_Manual_Vunit_PERC` | `:CURSor:MANual:VUNit PERC` |  | yes |
| `Set_Cursor_Manual_Vunit_SOUR` | `:CURSor:MANual:VUNit SOUR` |  | yes |
| `Set_Cursor_Mode` | `:CURSor:MODE <value>` | enum | yes |
| `Set_Cursor_Mode_AUTO` | `:CURSor:MODE AUTO` |  | yes |
| `Set_Cursor_Mode_MAN` | `:CURSor:MODE MAN` |  | yes |
| `Set_Cursor_Mode_OFF` | `:CURSor:MODE OFF` |  | yes |
| `Set_Cursor_Mode_TRAC` | `:CURSor:MODE TRAC` |  | yes |
| `Set_Cursor_Mode_XY` | `:CURSor:MODE XY` |  | yes |
| `Set_Cursor_Track_Ax` | `:CURSor:TRACk:AX <value>` | integer | yes |
| `Set_Cursor_Track_Bx` | `:CURSor:TRACk:BX <value>` | integer | yes |
| `Set_Cursor_Track_Source` | `:CURSor:TRACk:SOURce<chan> <value>` | enum | yes |
| `Set_Cursor_Xy_Ax` | `:CURSor:XY:AX <value>` | integer | yes |
| `Set_Cursor_Xy_Ay` | `:CURSor:XY:AY <value>` | integer | yes |
| `Set_Cursor_Xy_Bx` | `:CURSor:XY:BX <value>` | integer | yes |
| `Set_Cursor_Xy_By` | `:CURSor:XY:BY <value>` | integer | yes |
| `Set_Data_Points` | `:DATA:POINts <value>` | integer | yes |
| `Set_Data_Points_Internal` | `:DATA:POINts:INTerpolate <value>` | unknown | yes |
| `Set_Data_Value` | `:DATA:VALue <value>` | numeric | yes |
| `Set_Decoder_Config_Endian` | `:DECoder1:CONFig:ENDian <value>` | bool | yes |
| `Set_Decoder_Config_Endian_OFF` | `:DECoder1:CONFig:ENDian OFF` |  | yes |
| `Set_Decoder_Config_Endian_ON` | `:DECoder1:CONFig:ENDian ON` |  | yes |
| `Set_Decoder_Config_Format` | `:DECoder1:CONFig:FORMat <value>` | bool | yes |
| `Set_Decoder_Config_Format_OFF` | `:DECoder1:CONFig:FORMat OFF` |  | yes |
| `Set_Decoder_Config_Format_ON` | `:DECoder1:CONFig:FORMat ON` |  | yes |
| `Set_Decoder_Config_Label` | `:DECoder1:CONFig:LABel <value>` | bool | yes |
| `Set_Decoder_Config_Label_OFF` | `:DECoder1:CONFig:LABel OFF` |  | yes |
| `Set_Decoder_Config_Label_ON` | `:DECoder1:CONFig:LABel ON` |  | yes |
| `Set_Decoder_Config_Line` | `:DECoder1:CONFig:LINE <value>` | bool | yes |
| `Set_Decoder_Config_Line_OFF` | `:DECoder1:CONFig:LINE OFF` |  | yes |
| `Set_Decoder_Config_Line_ON` | `:DECoder1:CONFig:LINE ON` |  | yes |
| `Set_Decoder_Config_Width` | `:DECoder1:CONFig:WIDth <value>` | bool | yes |
| `Set_Decoder_Config_Width_OFF` | `:DECoder1:CONFig:WIDth OFF` |  | yes |
| `Set_Decoder_Config_Width_ON` | `:DECoder1:CONFig:WIDth ON` |  | yes |
| `Set_Decoder_Display` | `:DECoder1:DISPlay <value>` | bool | yes |
| `Set_Decoder_Display_OFF` | `:DECoder1:DISPlay OFF` |  | yes |
| `Set_Decoder_Display_ON` | `:DECoder1:DISPlay ON` |  | yes |
| `Set_Decoder_Format` | `:DECoder1:FORMat <value>` | enum | yes |
| `Set_Decoder_Format_ASC` | `:DECoder1:FORMat ASC` |  | yes |
| `Set_Decoder_Format_BIN` | `:DECoder1:FORMat BIN` |  | yes |
| `Set_Decoder_Format_DEC` | `:DECoder1:FORMat DEC` |  | yes |
| `Set_Decoder_Format_HEX` | `:DECoder1:FORMat HEX` |  | yes |
| `Set_Decoder_Format_LINE` | `:DECoder1:FORMat LINE` |  | yes |
| `Set_Decoder_Iic_Address` | `:DECoder1:IIC:ADDRess <value>` | enum | yes |
| `Set_Decoder_Iic_Address_NORM` | `:DECoder1:IIC:ADDRess NORM` |  | yes |
| `Set_Decoder_Iic_Address_RW` | `:DECoder1:IIC:ADDRess RW` |  | yes |
| `Set_Decoder_Iic_Clk` | `:DECoder1:IIC:CLK <value>` | enum | yes |
| `Set_Decoder_Iic_Clk_CHAN1` | `:DECoder1:IIC:CLK CHAN1` |  | yes |
| `Set_Decoder_Iic_Clk_CHAN2` | `:DECoder1:IIC:CLK CHAN2` |  | yes |
| `Set_Decoder_Iic_Clk_CHAN3` | `:DECoder1:IIC:CLK CHAN3` |  | yes |
| `Set_Decoder_Iic_Clk_CHAN4` | `:DECoder1:IIC:CLK CHAN4` |  | yes |
| `Set_Decoder_Iic_Clk_D0` | `:DECoder1:IIC:CLK D0` |  | yes |
| `Set_Decoder_Iic_Clk_D1` | `:DECoder1:IIC:CLK D1` |  | yes |
| `Set_Decoder_Iic_Clk_D10` | `:DECoder1:IIC:CLK D10` |  | yes |
| `Set_Decoder_Iic_Clk_D11` | `:DECoder1:IIC:CLK D11` |  | yes |
| `Set_Decoder_Iic_Clk_D12` | `:DECoder1:IIC:CLK D12` |  | yes |
| `Set_Decoder_Iic_Clk_D13` | `:DECoder1:IIC:CLK D13` |  | yes |
| `Set_Decoder_Iic_Clk_D14` | `:DECoder1:IIC:CLK D14` |  | yes |
| `Set_Decoder_Iic_Clk_D15` | `:DECoder1:IIC:CLK D15` |  | yes |
| `Set_Decoder_Iic_Clk_D2` | `:DECoder1:IIC:CLK D2` |  | yes |
| `Set_Decoder_Iic_Clk_D3` | `:DECoder1:IIC:CLK D3` |  | yes |
| `Set_Decoder_Iic_Clk_D4` | `:DECoder1:IIC:CLK D4` |  | yes |
| `Set_Decoder_Iic_Clk_D5` | `:DECoder1:IIC:CLK D5` |  | yes |
| `Set_Decoder_Iic_Clk_D6` | `:DECoder1:IIC:CLK D6` |  | yes |
| `Set_Decoder_Iic_Clk_D7` | `:DECoder1:IIC:CLK D7` |  | yes |
| `Set_Decoder_Iic_Clk_D8` | `:DECoder1:IIC:CLK D8` |  | yes |
| `Set_Decoder_Iic_Clk_D9` | `:DECoder1:IIC:CLK D9` |  | yes |
| `Set_Decoder_Iic_Data` | `:DECoder1:IIC:DATA <value>` | enum | yes |
| `Set_Decoder_Iic_Data_CHAN1` | `:DECoder1:IIC:DATA CHAN1` |  | yes |
| `Set_Decoder_Iic_Data_CHAN2` | `:DECoder1:IIC:DATA CHAN2` |  | yes |
| `Set_Decoder_Iic_Data_CHAN3` | `:DECoder1:IIC:DATA CHAN3` |  | yes |
| `Set_Decoder_Iic_Data_CHAN4` | `:DECoder1:IIC:DATA CHAN4` |  | yes |
| `Set_Decoder_Iic_Data_D0` | `:DECoder1:IIC:DATA D0` |  | yes |
| `Set_Decoder_Iic_Data_D1` | `:DECoder1:IIC:DATA D1` |  | yes |
| `Set_Decoder_Iic_Data_D10` | `:DECoder1:IIC:DATA D10` |  | yes |
| `Set_Decoder_Iic_Data_D11` | `:DECoder1:IIC:DATA D11` |  | yes |
| `Set_Decoder_Iic_Data_D12` | `:DECoder1:IIC:DATA D12` |  | yes |
| `Set_Decoder_Iic_Data_D13` | `:DECoder1:IIC:DATA D13` |  | yes |
| `Set_Decoder_Iic_Data_D14` | `:DECoder1:IIC:DATA D14` |  | yes |
| `Set_Decoder_Iic_Data_D15` | `:DECoder1:IIC:DATA D15` |  | yes |
| `Set_Decoder_Iic_Data_D2` | `:DECoder1:IIC:DATA D2` |  | yes |
| `Set_Decoder_Iic_Data_D3` | `:DECoder1:IIC:DATA D3` |  | yes |
| `Set_Decoder_Iic_Data_D4` | `:DECoder1:IIC:DATA D4` |  | yes |
| `Set_Decoder_Iic_Data_D5` | `:DECoder1:IIC:DATA D5` |  | yes |
| `Set_Decoder_Iic_Data_D6` | `:DECoder1:IIC:DATA D6` |  | yes |
| `Set_Decoder_Iic_Data_D7` | `:DECoder1:IIC:DATA D7` |  | yes |
| `Set_Decoder_Iic_Data_D8` | `:DECoder1:IIC:DATA D8` |  | yes |
| `Set_Decoder_Iic_Data_D9` | `:DECoder1:IIC:DATA D9` |  | yes |
| `Set_Decoder_Mode` | `:DECoder1:MODE <value>` | enum | yes |
| `Set_Decoder_Mode_IIC` | `:DECoder1:MODE IIC` |  | yes |
| `Set_Decoder_Mode_PAR` | `:DECoder1:MODE PAR` |  | yes |
| `Set_Decoder_Mode_SPI` | `:DECoder1:MODE SPI` |  | yes |
| `Set_Decoder_Mode_UART` | `:DECoder1:MODE UART` |  | yes |
| `Set_Decoder_Parallel_Bitx` | `:DECoder1:PARallel:BITX <value>` | integer | yes |
| `Set_Decoder_Parallel_Ccompensation` | `:DECoder1:PARallel:CCOMpensation <value>` | numeric | yes |
| `Set_Decoder_Parallel_Clk` | `:DECoder1:PARallel:CLK <value>` | enum | yes |
| `Set_Decoder_Parallel_Clk_CHAN1` | `:DECoder1:PARallel:CLK CHAN1` |  | yes |
| `Set_Decoder_Parallel_Clk_CHAN2` | `:DECoder1:PARallel:CLK CHAN2` |  | yes |
| `Set_Decoder_Parallel_Clk_CHAN3` | `:DECoder1:PARallel:CLK CHAN3` |  | yes |
| `Set_Decoder_Parallel_Clk_CHAN4` | `:DECoder1:PARallel:CLK CHAN4` |  | yes |
| `Set_Decoder_Parallel_Clk_D0` | `:DECoder1:PARallel:CLK D0` |  | yes |
| `Set_Decoder_Parallel_Clk_D1` | `:DECoder1:PARallel:CLK D1` |  | yes |
| `Set_Decoder_Parallel_Clk_D10` | `:DECoder1:PARallel:CLK D10` |  | yes |
| `Set_Decoder_Parallel_Clk_D11` | `:DECoder1:PARallel:CLK D11` |  | yes |
| `Set_Decoder_Parallel_Clk_D12` | `:DECoder1:PARallel:CLK D12` |  | yes |
| `Set_Decoder_Parallel_Clk_D13` | `:DECoder1:PARallel:CLK D13` |  | yes |
| `Set_Decoder_Parallel_Clk_D14` | `:DECoder1:PARallel:CLK D14` |  | yes |
| `Set_Decoder_Parallel_Clk_D15` | `:DECoder1:PARallel:CLK D15` |  | yes |
| `Set_Decoder_Parallel_Clk_D2` | `:DECoder1:PARallel:CLK D2` |  | yes |
| `Set_Decoder_Parallel_Clk_D3` | `:DECoder1:PARallel:CLK D3` |  | yes |
| `Set_Decoder_Parallel_Clk_D4` | `:DECoder1:PARallel:CLK D4` |  | yes |
| `Set_Decoder_Parallel_Clk_D5` | `:DECoder1:PARallel:CLK D5` |  | yes |
| `Set_Decoder_Parallel_Clk_D6` | `:DECoder1:PARallel:CLK D6` |  | yes |
| `Set_Decoder_Parallel_Clk_D7` | `:DECoder1:PARallel:CLK D7` |  | yes |
| `Set_Decoder_Parallel_Clk_D8` | `:DECoder1:PARallel:CLK D8` |  | yes |
| `Set_Decoder_Parallel_Clk_D9` | `:DECoder1:PARallel:CLK D9` |  | yes |
| `Set_Decoder_Parallel_Clk_OFF` | `:DECoder1:PARallel:CLK OFF` |  | yes |
| `Set_Decoder_Parallel_Edge` | `:DECoder1:PARallel:EDGE <value>` | enum | yes |
| `Set_Decoder_Parallel_Edge_BOTH` | `:DECoder1:PARallel:EDGE BOTH` |  | yes |
| `Set_Decoder_Parallel_Edge_FALL` | `:DECoder1:PARallel:EDGE FALL` |  | yes |
| `Set_Decoder_Parallel_Edge_RISE` | `:DECoder1:PARallel:EDGE RISE` |  | yes |
| `Set_Decoder_Parallel_Nreject` | `:DECoder1:PARallel:NREJect <value>` | bool | yes |
| `Set_Decoder_Parallel_Nreject_OFF` | `:DECoder1:PARallel:NREJect OFF` |  | yes |
| `Set_Decoder_Parallel_Nreject_ON` | `:DECoder1:PARallel:NREJect ON` |  | yes |
| `Set_Decoder_Parallel_Nrtime` | `:DECoder1:PARallel:NRTime <value>` | numeric | yes |
| `Set_Decoder_Parallel_Plot` | `:DECoder1:PARallel:PLOT <value>` | bool | yes |
| `Set_Decoder_Parallel_Plot_OFF` | `:DECoder1:PARallel:PLOT OFF` |  | yes |
| `Set_Decoder_Parallel_Plot_ON` | `:DECoder1:PARallel:PLOT ON` |  | yes |
| `Set_Decoder_Parallel_Polarity` | `:DECoder1:PARallel:POLarity <value>` | enum | yes |
| `Set_Decoder_Parallel_Polarity_NEG` | `:DECoder1:PARallel:POLarity NEG` |  | yes |
| `Set_Decoder_Parallel_Polarity_POS` | `:DECoder1:PARallel:POLarity POS` |  | yes |
| `Set_Decoder_Parallel_Source` | `:DECoder1:PARallel:SOURce <value>` | enum | yes |
| `Set_Decoder_Parallel_Source_CHAN1` | `:DECoder1:PARallel:SOURce CHAN1` |  | yes |
| `Set_Decoder_Parallel_Source_CHAN2` | `:DECoder1:PARallel:SOURce CHAN2` |  | yes |
| `Set_Decoder_Parallel_Source_CHAN3` | `:DECoder1:PARallel:SOURce CHAN3` |  | yes |
| `Set_Decoder_Parallel_Source_CHAN4` | `:DECoder1:PARallel:SOURce CHAN4` |  | yes |
| `Set_Decoder_Parallel_Source_D0` | `:DECoder1:PARallel:SOURce D0` |  | yes |
| `Set_Decoder_Parallel_Source_D1` | `:DECoder1:PARallel:SOURce D1` |  | yes |
| `Set_Decoder_Parallel_Source_D10` | `:DECoder1:PARallel:SOURce D10` |  | yes |
| `Set_Decoder_Parallel_Source_D11` | `:DECoder1:PARallel:SOURce D11` |  | yes |
| `Set_Decoder_Parallel_Source_D12` | `:DECoder1:PARallel:SOURce D12` |  | yes |
| `Set_Decoder_Parallel_Source_D13` | `:DECoder1:PARallel:SOURce D13` |  | yes |
| `Set_Decoder_Parallel_Source_D14` | `:DECoder1:PARallel:SOURce D14` |  | yes |
| `Set_Decoder_Parallel_Source_D15` | `:DECoder1:PARallel:SOURce D15` |  | yes |
| `Set_Decoder_Parallel_Source_D2` | `:DECoder1:PARallel:SOURce D2` |  | yes |
| `Set_Decoder_Parallel_Source_D3` | `:DECoder1:PARallel:SOURce D3` |  | yes |
| `Set_Decoder_Parallel_Source_D4` | `:DECoder1:PARallel:SOURce D4` |  | yes |
| `Set_Decoder_Parallel_Source_D5` | `:DECoder1:PARallel:SOURce D5` |  | yes |
| `Set_Decoder_Parallel_Source_D6` | `:DECoder1:PARallel:SOURce D6` |  | yes |
| `Set_Decoder_Parallel_Source_D7` | `:DECoder1:PARallel:SOURce D7` |  | yes |
| `Set_Decoder_Parallel_Source_D8` | `:DECoder1:PARallel:SOURce D8` |  | yes |
| `Set_Decoder_Parallel_Source_D9` | `:DECoder1:PARallel:SOURce D9` |  | yes |
| `Set_Decoder_Parallel_Width` | `:DECoder1:PARallel:WIDTh <value>` | integer | yes |
| `Set_Decoder_Positive` | `:DECoder1:POSition <value>` | integer | yes |
| `Set_Decoder_Spi_Clk` | `:DECoder1:SPI:CLK <value>` | enum | yes |
| `Set_Decoder_Spi_Clk_CHAN1` | `:DECoder1:SPI:CLK CHAN1` |  | yes |
| `Set_Decoder_Spi_Clk_CHAN2` | `:DECoder1:SPI:CLK CHAN2` |  | yes |
| `Set_Decoder_Spi_Clk_CHAN3` | `:DECoder1:SPI:CLK CHAN3` |  | yes |
| `Set_Decoder_Spi_Clk_CHAN4` | `:DECoder1:SPI:CLK CHAN4` |  | yes |
| `Set_Decoder_Spi_Clk_D0` | `:DECoder1:SPI:CLK D0` |  | yes |
| `Set_Decoder_Spi_Clk_D1` | `:DECoder1:SPI:CLK D1` |  | yes |
| `Set_Decoder_Spi_Clk_D10` | `:DECoder1:SPI:CLK D10` |  | yes |
| `Set_Decoder_Spi_Clk_D11` | `:DECoder1:SPI:CLK D11` |  | yes |
| `Set_Decoder_Spi_Clk_D12` | `:DECoder1:SPI:CLK D12` |  | yes |
| `Set_Decoder_Spi_Clk_D13` | `:DECoder1:SPI:CLK D13` |  | yes |
| `Set_Decoder_Spi_Clk_D14` | `:DECoder1:SPI:CLK D14` |  | yes |
| `Set_Decoder_Spi_Clk_D15` | `:DECoder1:SPI:CLK D15` |  | yes |
| `Set_Decoder_Spi_Clk_D2` | `:DECoder1:SPI:CLK D2` |  | yes |
| `Set_Decoder_Spi_Clk_D3` | `:DECoder1:SPI:CLK D3` |  | yes |
| `Set_Decoder_Spi_Clk_D4` | `:DECoder1:SPI:CLK D4` |  | yes |
| `Set_Decoder_Spi_Clk_D5` | `:DECoder1:SPI:CLK D5` |  | yes |
| `Set_Decoder_Spi_Clk_D6` | `:DECoder1:SPI:CLK D6` |  | yes |
| `Set_Decoder_Spi_Clk_D7` | `:DECoder1:SPI:CLK D7` |  | yes |
| `Set_Decoder_Spi_Clk_D8` | `:DECoder1:SPI:CLK D8` |  | yes |
| `Set_Decoder_Spi_Clk_D9` | `:DECoder1:SPI:CLK D9` |  | yes |
| `Set_Decoder_Spi_Csrc` | `:DECoder1:SPI:CS <value>` | enum | yes |
| `Set_Decoder_Spi_Csrc_CHAN1` | `:DECoder1:SPI:CS CHAN1` |  | yes |
| `Set_Decoder_Spi_Csrc_CHAN2` | `:DECoder1:SPI:CS CHAN2` |  | yes |
| `Set_Decoder_Spi_Csrc_CHAN3` | `:DECoder1:SPI:CS CHAN3` |  | yes |
| `Set_Decoder_Spi_Csrc_CHAN4` | `:DECoder1:SPI:CS CHAN4` |  | yes |
| `Set_Decoder_Spi_Csrc_D0` | `:DECoder1:SPI:CS D0` |  | yes |
| `Set_Decoder_Spi_Csrc_D1` | `:DECoder1:SPI:CS D1` |  | yes |
| `Set_Decoder_Spi_Csrc_D10` | `:DECoder1:SPI:CS D10` |  | yes |
| `Set_Decoder_Spi_Csrc_D11` | `:DECoder1:SPI:CS D11` |  | yes |
| `Set_Decoder_Spi_Csrc_D12` | `:DECoder1:SPI:CS D12` |  | yes |
| `Set_Decoder_Spi_Csrc_D13` | `:DECoder1:SPI:CS D13` |  | yes |
| `Set_Decoder_Spi_Csrc_D14` | `:DECoder1:SPI:CS D14` |  | yes |
| `Set_Decoder_Spi_Csrc_D15` | `:DECoder1:SPI:CS D15` |  | yes |
| `Set_Decoder_Spi_Csrc_D2` | `:DECoder1:SPI:CS D2` |  | yes |
| `Set_Decoder_Spi_Csrc_D3` | `:DECoder1:SPI:CS D3` |  | yes |
| `Set_Decoder_Spi_Csrc_D4` | `:DECoder1:SPI:CS D4` |  | yes |
| `Set_Decoder_Spi_Csrc_D5` | `:DECoder1:SPI:CS D5` |  | yes |
| `Set_Decoder_Spi_Csrc_D6` | `:DECoder1:SPI:CS D6` |  | yes |
| `Set_Decoder_Spi_Csrc_D7` | `:DECoder1:SPI:CS D7` |  | yes |
| `Set_Decoder_Spi_Csrc_D8` | `:DECoder1:SPI:CS D8` |  | yes |
| `Set_Decoder_Spi_Csrc_D9` | `:DECoder1:SPI:CS D9` |  | yes |
| `Set_Decoder_Spi_Edge` | `:DECoder1:SPI:EDGE <value>` | enum | yes |
| `Set_Decoder_Spi_Edge_FALL` | `:DECoder1:SPI:EDGE FALL` |  | yes |
| `Set_Decoder_Spi_Edge_RISE` | `:DECoder1:SPI:EDGE RISE` |  | yes |
| `Set_Decoder_Spi_Endian` | `:DECoder1:SPI:ENDian <value>` | enum | yes |
| `Set_Decoder_Spi_Endian_LSB` | `:DECoder1:SPI:ENDian LSB` |  | yes |
| `Set_Decoder_Spi_Endian_MSB` | `:DECoder1:SPI:ENDian MSB` |  | yes |
| `Set_Decoder_Spi_Miso` | `:DECoder1:SPI:MISO <value>` | enum | yes |
| `Set_Decoder_Spi_Miso_CHAN1` | `:DECoder1:SPI:MISO CHAN1` |  | yes |
| `Set_Decoder_Spi_Miso_CHAN2` | `:DECoder1:SPI:MISO CHAN2` |  | yes |
| `Set_Decoder_Spi_Miso_CHAN3` | `:DECoder1:SPI:MISO CHAN3` |  | yes |
| `Set_Decoder_Spi_Miso_CHAN4` | `:DECoder1:SPI:MISO CHAN4` |  | yes |
| `Set_Decoder_Spi_Miso_D0` | `:DECoder1:SPI:MISO D0` |  | yes |
| `Set_Decoder_Spi_Miso_D1` | `:DECoder1:SPI:MISO D1` |  | yes |
| `Set_Decoder_Spi_Miso_D10` | `:DECoder1:SPI:MISO D10` |  | yes |
| `Set_Decoder_Spi_Miso_D11` | `:DECoder1:SPI:MISO D11` |  | yes |
| `Set_Decoder_Spi_Miso_D12` | `:DECoder1:SPI:MISO D12` |  | yes |
| `Set_Decoder_Spi_Miso_D13` | `:DECoder1:SPI:MISO D13` |  | yes |
| `Set_Decoder_Spi_Miso_D14` | `:DECoder1:SPI:MISO D14` |  | yes |
| `Set_Decoder_Spi_Miso_D15` | `:DECoder1:SPI:MISO D15` |  | yes |
| `Set_Decoder_Spi_Miso_D2` | `:DECoder1:SPI:MISO D2` |  | yes |
| `Set_Decoder_Spi_Miso_D3` | `:DECoder1:SPI:MISO D3` |  | yes |
| `Set_Decoder_Spi_Miso_D4` | `:DECoder1:SPI:MISO D4` |  | yes |
| `Set_Decoder_Spi_Miso_D5` | `:DECoder1:SPI:MISO D5` |  | yes |
| `Set_Decoder_Spi_Miso_D6` | `:DECoder1:SPI:MISO D6` |  | yes |
| `Set_Decoder_Spi_Miso_D7` | `:DECoder1:SPI:MISO D7` |  | yes |
| `Set_Decoder_Spi_Miso_D8` | `:DECoder1:SPI:MISO D8` |  | yes |
| `Set_Decoder_Spi_Miso_D9` | `:DECoder1:SPI:MISO D9` |  | yes |
| `Set_Decoder_Spi_Miso_OFF` | `:DECoder1:SPI:MISO OFF` |  | yes |
| `Set_Decoder_Spi_Mode` | `:DECoder1:SPI:MODE <value>` | enum | yes |
| `Set_Decoder_Spi_Mode_CS` | `:DECoder1:SPI:MODE CS` |  | yes |
| `Set_Decoder_Spi_Mode_TIM` | `:DECoder1:SPI:MODE TIM` |  | yes |
| `Set_Decoder_Spi_Mosi` | `:DECoder1:SPI:MOSI <value>` | enum | yes |
| `Set_Decoder_Spi_Mosi_CHAN1` | `:DECoder1:SPI:MOSI CHAN1` |  | yes |
| `Set_Decoder_Spi_Mosi_CHAN2` | `:DECoder1:SPI:MOSI CHAN2` |  | yes |
| `Set_Decoder_Spi_Mosi_CHAN3` | `:DECoder1:SPI:MOSI CHAN3` |  | yes |
| `Set_Decoder_Spi_Mosi_CHAN4` | `:DECoder1:SPI:MOSI CHAN4` |  | yes |
| `Set_Decoder_Spi_Mosi_D0` | `:DECoder1:SPI:MOSI D0` |  | yes |
| `Set_Decoder_Spi_Mosi_D1` | `:DECoder1:SPI:MOSI D1` |  | yes |
| `Set_Decoder_Spi_Mosi_D10` | `:DECoder1:SPI:MOSI D10` |  | yes |
| `Set_Decoder_Spi_Mosi_D11` | `:DECoder1:SPI:MOSI D11` |  | yes |
| `Set_Decoder_Spi_Mosi_D12` | `:DECoder1:SPI:MOSI D12` |  | yes |
| `Set_Decoder_Spi_Mosi_D13` | `:DECoder1:SPI:MOSI D13` |  | yes |
| `Set_Decoder_Spi_Mosi_D14` | `:DECoder1:SPI:MOSI D14` |  | yes |
| `Set_Decoder_Spi_Mosi_D15` | `:DECoder1:SPI:MOSI D15` |  | yes |
| `Set_Decoder_Spi_Mosi_D2` | `:DECoder1:SPI:MOSI D2` |  | yes |
| `Set_Decoder_Spi_Mosi_D3` | `:DECoder1:SPI:MOSI D3` |  | yes |
| `Set_Decoder_Spi_Mosi_D4` | `:DECoder1:SPI:MOSI D4` |  | yes |
| `Set_Decoder_Spi_Mosi_D5` | `:DECoder1:SPI:MOSI D5` |  | yes |
| `Set_Decoder_Spi_Mosi_D6` | `:DECoder1:SPI:MOSI D6` |  | yes |
| `Set_Decoder_Spi_Mosi_D7` | `:DECoder1:SPI:MOSI D7` |  | yes |
| `Set_Decoder_Spi_Mosi_D8` | `:DECoder1:SPI:MOSI D8` |  | yes |
| `Set_Decoder_Spi_Mosi_D9` | `:DECoder1:SPI:MOSI D9` |  | yes |
| `Set_Decoder_Spi_Mosi_OFF` | `:DECoder1:SPI:MOSI OFF` |  | yes |
| `Set_Decoder_Spi_Polarity` | `:DECoder1:SPI:POLarity <value>` | enum | yes |
| `Set_Decoder_Spi_Polarity_NEG` | `:DECoder1:SPI:POLarity NEG` |  | yes |
| `Set_Decoder_Spi_Polarity_POS` | `:DECoder1:SPI:POLarity POS` |  | yes |
| `Set_Decoder_Spi_Select` | `:DECoder1:SPI:SELect <value>` | enum | yes |
| `Set_Decoder_Spi_Select_CS` | `:DECoder1:SPI:SELect CS` |  | yes |
| `Set_Decoder_Spi_Select_NCS` | `:DECoder1:SPI:SELect NCS` |  | yes |
| `Set_Decoder_Spi_Timebase` | `:DECoder1:SPI:TIMeout <value>` | numeric | yes |
| `Set_Decoder_Spi_Width` | `:DECoder1:SPI:WIDTh <value>` | integer | yes |
| `Set_Decoder_Threshold_Channel` | `:DECoder1:THREshold:CHANnel<chan> <value>` | numeric | yes |
| `Set_Decoder_Uart_Baud` | `:DECoder1:UART:BAUD <value>` | integer | yes |
| `Set_Decoder_Uart_Endian` | `:DECoder1:UART:ENDian <value>` | enum | yes |
| `Set_Decoder_Uart_Endian_LSB` | `:DECoder1:UART:ENDian LSB` |  | yes |
| `Set_Decoder_Uart_Endian_MSB` | `:DECoder1:UART:ENDian MSB` |  | yes |
| `Set_Decoder_Uart_Parallel` | `:DECoder1:UART:PARity <value>` | enum | yes |
| `Set_Decoder_Uart_Parallel_EVEN` | `:DECoder1:UART:PARity EVEN` |  | yes |
| `Set_Decoder_Uart_Parallel_NONE` | `:DECoder1:UART:PARity NONE` |  | yes |
| `Set_Decoder_Uart_Parallel_ODD` | `:DECoder1:UART:PARity ODD` |  | yes |
| `Set_Decoder_Uart_Polarity` | `:DECoder1:UART:POLarity <value>` | enum | yes |
| `Set_Decoder_Uart_Polarity_NEG` | `:DECoder1:UART:POLarity NEG` |  | yes |
| `Set_Decoder_Uart_Polarity_POS` | `:DECoder1:UART:POLarity POS` |  | yes |
| `Set_Decoder_Uart_Rx` | `:DECoder1:UART:RX <value>` | enum | yes |
| `Set_Decoder_Uart_Rx_CHAN1` | `:DECoder1:UART:RX CHAN1` |  | yes |
| `Set_Decoder_Uart_Rx_CHAN2` | `:DECoder1:UART:RX CHAN2` |  | yes |
| `Set_Decoder_Uart_Rx_CHAN3` | `:DECoder1:UART:RX CHAN3` |  | yes |
| `Set_Decoder_Uart_Rx_CHAN4` | `:DECoder1:UART:RX CHAN4` |  | yes |
| `Set_Decoder_Uart_Rx_D0` | `:DECoder1:UART:RX D0` |  | yes |
| `Set_Decoder_Uart_Rx_D1` | `:DECoder1:UART:RX D1` |  | yes |
| `Set_Decoder_Uart_Rx_D10` | `:DECoder1:UART:RX D10` |  | yes |
| `Set_Decoder_Uart_Rx_D11` | `:DECoder1:UART:RX D11` |  | yes |
| `Set_Decoder_Uart_Rx_D12` | `:DECoder1:UART:RX D12` |  | yes |
| `Set_Decoder_Uart_Rx_D13` | `:DECoder1:UART:RX D13` |  | yes |
| `Set_Decoder_Uart_Rx_D14` | `:DECoder1:UART:RX D14` |  | yes |
| `Set_Decoder_Uart_Rx_D15` | `:DECoder1:UART:RX D15` |  | yes |
| `Set_Decoder_Uart_Rx_D2` | `:DECoder1:UART:RX D2` |  | yes |
| `Set_Decoder_Uart_Rx_D3` | `:DECoder1:UART:RX D3` |  | yes |
| `Set_Decoder_Uart_Rx_D4` | `:DECoder1:UART:RX D4` |  | yes |
| `Set_Decoder_Uart_Rx_D5` | `:DECoder1:UART:RX D5` |  | yes |
| `Set_Decoder_Uart_Rx_D6` | `:DECoder1:UART:RX D6` |  | yes |
| `Set_Decoder_Uart_Rx_D7` | `:DECoder1:UART:RX D7` |  | yes |
| `Set_Decoder_Uart_Rx_D8` | `:DECoder1:UART:RX D8` |  | yes |
| `Set_Decoder_Uart_Rx_D9` | `:DECoder1:UART:RX D9` |  | yes |
| `Set_Decoder_Uart_Rx_OFF` | `:DECoder1:UART:RX OFF` |  | yes |
| `Set_Decoder_Uart_Stop_1` | `:DECoder1:UART:STOP 1` |  | yes |
| `Set_Decoder_Uart_Stop_2` | `:DECoder1:UART:STOP 2` |  | yes |
| `Set_Decoder_Uart_Stop` | `:DECoder1:UART:STOP <value>` | enum | yes |
| `Set_Decoder_Uart_Tx` | `:DECoder1:UART:TX <value>` | enum | yes |
| `Set_Decoder_Uart_Tx_CHAN1` | `:DECoder1:UART:TX CHAN1` |  | yes |
| `Set_Decoder_Uart_Tx_CHAN2` | `:DECoder1:UART:TX CHAN2` |  | yes |
| `Set_Decoder_Uart_Tx_CHAN3` | `:DECoder1:UART:TX CHAN3` |  | yes |
| `Set_Decoder_Uart_Tx_CHAN4` | `:DECoder1:UART:TX CHAN4` |  | yes |
| `Set_Decoder_Uart_Tx_D0` | `:DECoder1:UART:TX D0` |  | yes |
| `Set_Decoder_Uart_Tx_D1` | `:DECoder1:UART:TX D1` |  | yes |
| `Set_Decoder_Uart_Tx_D10` | `:DECoder1:UART:TX D10` |  | yes |
| `Set_Decoder_Uart_Tx_D11` | `:DECoder1:UART:TX D11` |  | yes |
| `Set_Decoder_Uart_Tx_D12` | `:DECoder1:UART:TX D12` |  | yes |
| `Set_Decoder_Uart_Tx_D13` | `:DECoder1:UART:TX D13` |  | yes |
| `Set_Decoder_Uart_Tx_D14` | `:DECoder1:UART:TX D14` |  | yes |
| `Set_Decoder_Uart_Tx_D15` | `:DECoder1:UART:TX D15` |  | yes |
| `Set_Decoder_Uart_Tx_D2` | `:DECoder1:UART:TX D2` |  | yes |
| `Set_Decoder_Uart_Tx_D3` | `:DECoder1:UART:TX D3` |  | yes |
| `Set_Decoder_Uart_Tx_D4` | `:DECoder1:UART:TX D4` |  | yes |
| `Set_Decoder_Uart_Tx_D5` | `:DECoder1:UART:TX D5` |  | yes |
| `Set_Decoder_Uart_Tx_D6` | `:DECoder1:UART:TX D6` |  | yes |
| `Set_Decoder_Uart_Tx_D7` | `:DECoder1:UART:TX D7` |  | yes |
| `Set_Decoder_Uart_Tx_D8` | `:DECoder1:UART:TX D8` |  | yes |
| `Set_Decoder_Uart_Tx_D9` | `:DECoder1:UART:TX D9` |  | yes |
| `Set_Decoder_Uart_Tx_OFF` | `:DECoder1:UART:TX OFF` |  | yes |
| `Set_Decoder_Uart_Width` | `:DECoder1:UART:WIDTh <value>` | integer | yes |
| `Set_Config_Endian` | `:DECoder<n>:CONFig:ENDian <value>` | unknown | yes |
| `Set_Config_Format` | `:DECoder<n>:CONFig:FORMat <value>` | bool | yes |
| `Set_Config_Label` | `:DECoder<n>:CONFig:LABel <value>` | unknown | yes |
| `Set_Config_Line` | `:DECoder<n>:CONFig:LINE <value>` | unknown | yes |
| `Set_Config_Width` | `:DECoder<n>:CONFig:WIDth <value>` | numeric | yes |
| `Set_Iic_Address` | `:DECoder<n>:IIC:ADDRess <value>` | integer | yes |
| `Set_Iic_Clk` | `:DECoder<n>:IIC:CLK <value>` | unknown | yes |
| `Set_Iic_Data` | `:DECoder<n>:IIC:DATA <value>` | block | yes |
| `Set_Parallel_Bitx` | `:DECoder<n>:PARallel:BITX <value>` | unknown | yes |
| `Set_Parallel_Ccompensation` | `:DECoder<n>:PARallel:CCOMpensation <value>` | unknown | yes |
| `Set_Parallel_Clk` | `:DECoder<n>:PARallel:CLK <value>` | unknown | yes |
| `Set_Parallel_Edge` | `:DECoder<n>:PARallel:EDGE <value>` | unknown | yes |
| `Set_Parallel_Nreject` | `:DECoder<n>:PARallel:NREJect <value>` | unknown | yes |
| `Set_Parallel_Nrtime` | `:DECoder<n>:PARallel:NRTime <value>` | numeric | yes |
| `Set_Parallel_Plot` | `:DECoder<n>:PARallel:PLOT <value>` | unknown | yes |
| `Set_Parallel_Polarity` | `:DECoder<n>:PARallel:POLarity <value>` | enum | yes |
| `Set_Parallel_Source` | `:DECoder<n>:PARallel:SOURce <value>` | enum | yes |
| `Set_Parallel_Width` | `:DECoder<n>:PARallel:WIDTh <value>` | numeric | yes |
| `Set_Spi_Clk` | `:DECoder<n>:SPI:CLK <value>` | unknown | yes |
| `Set_Spi_Csrc` | `:DECoder<n>:SPI:CS <value>` | unknown | yes |
| `Set_Spi_Edge` | `:DECoder<n>:SPI:EDGE <value>` | unknown | yes |
| `Set_Spi_Endian` | `:DECoder<n>:SPI:ENDian <value>` | unknown | yes |
| `Set_Spi_Miso` | `:DECoder<n>:SPI:MISO <value>` | unknown | yes |
| `Set_Spi_Mode` | `:DECoder<n>:SPI:MODE <value>` | enum | yes |
| `Set_Spi_Mosi` | `:DECoder<n>:SPI:MOSI <value>` | unknown | yes |
| `Set_Spi_Polarity` | `:DECoder<n>:SPI:POLarity <value>` | enum | yes |
| `Set_Spi_Select` | `:DECoder<n>:SPI:SELect <value>` | enum | yes |
| `Set_Spi_Timebase` | `:DECoder<n>:SPI:TIMeout <value>` | numeric | yes |
| `Set_Spi_Width` | `:DECoder<n>:SPI:WIDTh <value>` | numeric | yes |
| `Set_Threshold_Channel` | `:DECoder<n>:THREshold:CHANnel<chan> <value>` | numeric | yes |
| `Set_Uart_Baud` | `:DECoder<n>:UART:BAUD <value>` | unknown | yes |
| `Set_Uart_Endian` | `:DECoder<n>:UART:ENDian <value>` | unknown | yes |
| `Set_Uart_Parallel` | `:DECoder<n>:UART:PARity <value>` | unknown | yes |
| `Set_Uart_Polarity` | `:DECoder<n>:UART:POLarity <value>` | enum | yes |
| `Set_Uart_Rx` | `:DECoder<n>:UART:RX <value>` | unknown | yes |
| `Set_Uart_Stop` | `:DECoder<n>:UART:STOP <value>` | numeric | yes |
| `Set_Uart_Tx` | `:DECoder<n>:UART:TX <value>` | unknown | yes |
| `Set_Uart_Width` | `:DECoder<n>:UART:WIDTh <value>` | numeric | yes |
| `Set_Display_Gbrightness` | `:DISPlay:GBRightness <value>` | integer | yes |
| `Set_Display_Grading_Time_1` | `:DISPlay:GRADing:TIME 1` |  | yes |
| `Set_Display_Grading_Time_10` | `:DISPlay:GRADing:TIME 10` |  | yes |
| `Set_Display_Grading_Time_5` | `:DISPlay:GRADing:TIME 5` |  | yes |
| `Set_Display_Grading_Time` | `:DISPlay:GRADing:TIME <value>` | enum | yes |
| `Set_Display_Grading_Time_INF` | `:DISPlay:GRADing:TIME INF` |  | yes |
| `Set_Display_Grading_Time_MIN` | `:DISPlay:GRADing:TIME MIN` |  | yes |
| `Set_Display_Grid` | `:DISPlay:GRID <value>` | enum | yes |
| `Set_Display_Grid_FULL` | `:DISPlay:GRID FULL` |  | yes |
| `Set_Display_Grid_HALF` | `:DISPlay:GRID HALF` |  | yes |
| `Set_Display_Grid_NONE` | `:DISPlay:GRID NONE` |  | yes |
| `Set_Display_Wbrightness` | `:DISPlay:WBRightness <value>` | integer | yes |
| `Set_Etable_Color` | `:ETABle1:COLumn <value>` | enum | yes |
| `Set_Etable_Color_DATA` | `:ETABle1:COLumn DATA` |  | yes |
| `Set_Etable_Color_MISO` | `:ETABle1:COLumn MISO` |  | yes |
| `Set_Etable_Color_MOSI` | `:ETABle1:COLumn MOSI` |  | yes |
| `Set_Etable_Color_RX` | `:ETABle1:COLumn RX` |  | yes |
| `Set_Etable_Color_TX` | `:ETABle1:COLumn TX` |  | yes |
| `Set_Etable_Display` | `:ETABle1:DISP <value>` | bool | yes |
| `Set_Etable_Display_OFF` | `:ETABle1:DISP OFF` |  | yes |
| `Set_Etable_Display_ON` | `:ETABle1:DISP ON` |  | yes |
| `Set_Etable_Format` | `:ETABle1:FORMat <value>` | enum | yes |
| `Set_Etable_Format_ASC` | `:ETABle1:FORMat ASC` |  | yes |
| `Set_Etable_Format_DEC` | `:ETABle1:FORMat DEC` |  | yes |
| `Set_Etable_Format_HEX` | `:ETABle1:FORMat HEX` |  | yes |
| `Set_Etable_Row` | `:ETABle1:ROW <value>` | integer | yes |
| `Set_Etable_Sort` | `:ETABle1:SORT <value>` | enum | yes |
| `Set_Etable_Sort_ASC` | `:ETABle1:SORT ASC` |  | yes |
| `Set_Etable_Sort_DESC` | `:ETABle1:SORT DESC` |  | yes |
| `Set_Etable_View` | `:ETABle1:VIEW <value>` | enum | yes |
| `Set_Etable_View_DET` | `:ETABle1:VIEW DET` |  | yes |
| `Set_Etable_View_PACK` | `:ETABle1:VIEW PACK` |  | yes |
| `Set_Etable_View_PAYL` | `:ETABle1:VIEW PAYL` |  | yes |
| `Set_Frequency_Fixed` | `:FREQuency:FIXed <value>` | unknown | yes |
| `Set_Function_Ramp_Symmetry` | `:FUNCtion:RAMP:SYMMetry <value>` | unknown | yes |
| `Set_Function_Shape` | `:FUNCtion:SHAPe <value>` | enum | yes |
| `Set_Function_Shape_DC` | `:FUNCtion:SHAPe DC` |  | yes |
| `Set_Function_Shape_EXT` | `:FUNCtion:SHAPe EXT` |  | yes |
| `Set_Function_Shape_INTE` | `:FUNCtion:SHAPe INTE` |  | yes |
| `Set_Function_Shape_NOIS` | `:FUNCtion:SHAPe NOIS` |  | yes |
| `Set_Function_Shape_PULS` | `:FUNCtion:SHAPe PULS` |  | yes |
| `Set_Function_Shape_RAMP` | `:FUNCtion:SHAPe RAMP` |  | yes |
| `Set_Function_Shape_SIN` | `:FUNCtion:SHAPe SIN` |  | yes |
| `Set_Function_Shape_SQU` | `:FUNCtion:SHAPe SQU` |  | yes |
| `Set_Function_Wrecord_Enable` | `:FUNCtion:WRECord:ENABle <value>` | bool | yes |
| `Set_Function_Wrecord_Enable_OFF` | `:FUNCtion:WRECord:ENABle OFF` |  | yes |
| `Set_Function_Wrecord_Enable_ON` | `:FUNCtion:WRECord:ENABle ON` |  | yes |
| `Set_Function_Wrecord_Fend` | `:FUNCtion:WRECord:FEND <value>` | integer | yes |
| `Set_Function_Wrecord_Finterval` | `:FUNCtion:WRECord:FINTerval <value>` | numeric | yes |
| `Set_Function_Wrecord_Operator` | `:FUNCtion:WRECord:OPERate <value>` | enum | yes |
| `Set_Function_Wrecord_Operator_RUN` | `:FUNCtion:WRECord:OPERate RUN` |  | yes |
| `Set_Function_Wrecord_Operator_STOP` | `:FUNCtion:WRECord:OPERate STOP` |  | yes |
| `Set_Function_Wrecord_Prompt` | `:FUNCtion:WRECord:PROMpt <value>` | bool | yes |
| `Set_Function_Wrecord_Prompt_OFF` | `:FUNCtion:WRECord:PROMpt OFF` |  | yes |
| `Set_Function_Wrecord_Prompt_ON` | `:FUNCtion:WRECord:PROMpt ON` |  | yes |
| `Set_Function_Wreplay_Direction` | `:FUNCtion:WREPlay:DIRection <value>` | enum | yes |
| `Set_Function_Wreplay_Direction_BACK` | `:FUNCtion:WREPlay:DIRection BACK` |  | yes |
| `Set_Function_Wreplay_Direction_FORW` | `:FUNCtion:WREPlay:DIRection FORW` |  | yes |
| `Set_Function_Wreplay_Fcurrent` | `:FUNCtion:WREPlay:FCURrent <value>` | integer | yes |
| `Set_Function_Wreplay_Fend` | `:FUNCtion:WREPlay:FEND <value>` | integer | yes |
| `Set_Function_Wreplay_Finterval` | `:FUNCtion:WREPlay:FINTerval <value>` | numeric | yes |
| `Set_Function_Wreplay_Fstart` | `:FUNCtion:WREPlay:FSTart <value>` | integer | yes |
| `Set_Function_Wreplay_Mode` | `:FUNCtion:WREPlay:MODE <value>` | enum | yes |
| `Set_Function_Wreplay_Mode_REP` | `:FUNCtion:WREPlay:MODE REP` |  | yes |
| `Set_Function_Wreplay_Mode_SING` | `:FUNCtion:WREPlay:MODE SING` |  | yes |
| `Set_Function_Wreplay_Operator` | `:FUNCtion:WREPlay:OPERate <value>` | enum | yes |
| `Set_Function_Wreplay_Operator_PAUS` | `:FUNCtion:WREPlay:OPERate PAUS` |  | yes |
| `Set_Function_Wreplay_Operator_PLAY` | `:FUNCtion:WREPlay:OPERate PLAY` |  | yes |
| `Set_Function_Wreplay_Operator_STOP` | `:FUNCtion:WREPlay:OPERate STOP` |  | yes |
| `Set_La_Active` | `:LA:ACTive <value>` | enum | yes |
| `Set_La_Active_D0` | `:LA:ACTive D0` |  | yes |
| `Set_La_Active_D1` | `:LA:ACTive D1` |  | yes |
| `Set_La_Active_D10` | `:LA:ACTive D10` |  | yes |
| `Set_La_Active_D11` | `:LA:ACTive D11` |  | yes |
| `Set_La_Active_D12` | `:LA:ACTive D12` |  | yes |
| `Set_La_Active_D13` | `:LA:ACTive D13` |  | yes |
| `Set_La_Active_D14` | `:LA:ACTive D14` |  | yes |
| `Set_La_Active_D15` | `:LA:ACTive D15` |  | yes |
| `Set_La_Active_D2` | `:LA:ACTive D2` |  | yes |
| `Set_La_Active_D3` | `:LA:ACTive D3` |  | yes |
| `Set_La_Active_D4` | `:LA:ACTive D4` |  | yes |
| `Set_La_Active_D5` | `:LA:ACTive D5` |  | yes |
| `Set_La_Active_D6` | `:LA:ACTive D6` |  | yes |
| `Set_La_Active_D7` | `:LA:ACTive D7` |  | yes |
| `Set_La_Active_D8` | `:LA:ACTive D8` |  | yes |
| `Set_La_Active_D9` | `:LA:ACTive D9` |  | yes |
| `Set_La_Digital_Positive` | `:LA:DIGital1:POSition <value>` | integer | yes |
| `Set_La_Digital_Display` | `:LA:DIGital3:DISPlay <value>` | bool | yes |
| `Set_La_Digital_Display_OFF` | `:LA:DIGital3:DISPlay OFF` |  | yes |
| `Set_La_Digital_Display_ON` | `:LA:DIGital3:DISPlay ON` |  | yes |
| `Set_La_Display` | `:LA:DISPlay <value>` | bool | yes |
| `Set_La_Display_OFF` | `:LA:DISPlay OFF` |  | yes |
| `Set_La_Display_ON` | `:LA:DISPlay ON` |  | yes |
| `Set_La_Pod_Display` | `:LA:POD1:DISPlay <value>` | bool | yes |
| `Set_La_Pod_Display_OFF` | `:LA:POD1:DISPlay OFF` |  | yes |
| `Set_La_Pod_Display_ON` | `:LA:POD1:DISPlay ON` |  | yes |
| `Set_La_Pod_Threshold` | `:LA:POD1:THReshold <value>` | numeric | yes |
| `Set_La_Size` | `:LA:SIZE <value>` | enum | yes |
| `Set_La_Size_LARG` | `:LA:SIZE LARG` |  | yes |
| `Set_La_Size_SMAL` | `:LA:SIZE SMAL` |  | yes |
| `Set_La_Statistic` | `:LA:STATe <value>` | bool | yes |
| `Set_La_Statistic_OFF` | `:LA:STATe OFF` |  | yes |
| `Set_La_Statistic_ON` | `:LA:STATe ON` |  | yes |
| `Set_La_Tcalibrate` | `:LA:TCALibrate <value>` | numeric | yes |
| `Set_Mask_Enable` | `:MASK:ENABle <value>` | bool | yes |
| `Set_Mask_Enable_OFF` | `:MASK:ENABle OFF` |  | yes |
| `Set_Mask_Enable_ON` | `:MASK:ENABle ON` |  | yes |
| `Set_Mask_Mdisplay` | `:MASK:MDISplay <value>` | bool | yes |
| `Set_Mask_Mdisplay_OFF` | `:MASK:MDISplay OFF` |  | yes |
| `Set_Mask_Mdisplay_ON` | `:MASK:MDISplay ON` |  | yes |
| `Set_Mask_Operator` | `:MASK:OPERate <value>` | enum | yes |
| `Set_Mask_Operator_RUN` | `:MASK:OPERate RUN` |  | yes |
| `Set_Mask_Operator_STOP` | `:MASK:OPERate STOP` |  | yes |
| `Set_Mask_Output` | `:MASK:OUTPut <value>` | bool | yes |
| `Set_Mask_Output_OFF` | `:MASK:OUTPut OFF` |  | yes |
| `Set_Mask_Output_ON` | `:MASK:OUTPut ON` |  | yes |
| `Set_Mask_Sooutput` | `:MASK:SOOutput <value>` | bool | yes |
| `Set_Mask_Sooutput_OFF` | `:MASK:SOOutput OFF` |  | yes |
| `Set_Mask_Sooutput_ON` | `:MASK:SOOutput ON` |  | yes |
| `Set_Mask_Source` | `:MASK:SOURce <value>` | enum | yes |
| `Set_Mask_Source_CHAN1` | `:MASK:SOURce CHAN1` |  | yes |
| `Set_Mask_Source_CHAN2` | `:MASK:SOURce CHAN2` |  | yes |
| `Set_Mask_Source_CHAN3` | `:MASK:SOURce CHAN3` |  | yes |
| `Set_Mask_Source_CHAN4` | `:MASK:SOURce CHAN4` |  | yes |
| `Set_Math_Display` | `:MATH:DISPlay <value>` | bool | yes |
| `Set_Math_Display_OFF` | `:MATH:DISPlay OFF` |  | yes |
| `Set_Math_Display_ON` | `:MATH:DISPlay ON` |  | yes |
| `Set_Math_Fft_Hcenter` | `:MATH:FFT:HCENter <value>` | numeric | yes |
| `Set_Math_Fft_Hscale` | `:MATH:FFT:HSCale <value>` | numeric | yes |
| `Set_Math_Fft_Mode` | `:MATH:FFT:MODE <value>` | enum | yes |
| `Set_Math_Fft_Mode_MEM` | `:MATH:FFT:MODE MEM` |  | yes |
| `Set_Math_Fft_Mode_TRAC` | `:MATH:FFT:MODE TRAC` |  | yes |
| `Set_Math_Fft_Source` | `:MATH:FFT:SOURce <value>` | enum | yes |
| `Set_Math_Fft_Source_CHAN1` | `:MATH:FFT:SOURce CHAN1` |  | yes |
| `Set_Math_Fft_Source_CHAN2` | `:MATH:FFT:SOURce CHAN2` |  | yes |
| `Set_Math_Fft_Source_CHAN3` | `:MATH:FFT:SOURce CHAN3` |  | yes |
| `Set_Math_Fft_Source_CHAN4` | `:MATH:FFT:SOURce CHAN4` |  | yes |
| `Set_Math_Fft_Split` | `:MATH:FFT:SPLit <value>` | bool | yes |
| `Set_Math_Fft_Split_OFF` | `:MATH:FFT:SPLit OFF` |  | yes |
| `Set_Math_Fft_Split_ON` | `:MATH:FFT:SPLit ON` |  | yes |
| `Set_Math_Fft_Units` | `:MATH:FFT:UNIT <value>` | enum | yes |
| `Set_Math_Fft_Units_DB` | `:MATH:FFT:UNIT DB` |  | yes |
| `Set_Math_Fft_Units_VRMS` | `:MATH:FFT:UNIT VRMS` |  | yes |
| `Set_Math_Fft_Windows` | `:MATH:FFT:WINDow <value>` | enum | yes |
| `Set_Math_Fft_Windows_BLAC` | `:MATH:FFT:WINDow BLAC` |  | yes |
| `Set_Math_Fft_Windows_FLAT` | `:MATH:FFT:WINDow FLAT` |  | yes |
| `Set_Math_Fft_Windows_HAMM` | `:MATH:FFT:WINDow HAMM` |  | yes |
| `Set_Math_Fft_Windows_HANN` | `:MATH:FFT:WINDow HANN` |  | yes |
| `Set_Math_Fft_Windows_RECT` | `:MATH:FFT:WINDow RECT` |  | yes |
| `Set_Math_Fft_Windows_TRI` | `:MATH:FFT:WINDow TRI` |  | yes |
| `Set_Math_Invert` | `:MATH:INVert <value>` | bool | yes |
| `Set_Math_Invert_OFF` | `:MATH:INVert OFF` |  | yes |
| `Set_Math_Invert_ON` | `:MATH:INVert ON` |  | yes |
| `Set_Math_Lsou` | `:MATH:LSOUrce<chan> <value>` | enum | yes |
| `Set_Math_Offset` | `:MATH:OFFSet <value>` | numeric | yes |
| `Set_Math_Operator` | `:MATH:OPERator <value>` | enum | yes |
| `Set_Math_Operator_ABS` | `:MATH:OPERator ABS` |  | yes |
| `Set_Math_Operator_ADD` | `:MATH:OPERator ADD` |  | yes |
| `Set_Math_Operator_AND` | `:MATH:OPERator AND` |  | yes |
| `Set_Math_Operator_DIFF` | `:MATH:OPERator DIFF` |  | yes |
| `Set_Math_Operator_DIV` | `:MATH:OPERator DIV` |  | yes |
| `Set_Math_Operator_EXP` | `:MATH:OPERator EXP` |  | yes |
| `Set_Math_Operator_FFT` | `:MATH:OPERator FFT` |  | yes |
| `Set_Math_Operator_FILT` | `:MATH:OPERator FILT` |  | yes |
| `Set_Math_Operator_INTG` | `:MATH:OPERator INTG` |  | yes |
| `Set_Math_Operator_LN` | `:MATH:OPERator LN` |  | yes |
| `Set_Math_Operator_LOG` | `:MATH:OPERator LOG` |  | yes |
| `Set_Math_Operator_MULT` | `:MATH:OPERator MULT` |  | yes |
| `Set_Math_Operator_NOT` | `:MATH:OPERator NOT` |  | yes |
| `Set_Math_Operator_OR` | `:MATH:OPERator OR` |  | yes |
| `Set_Math_Operator_SQRT` | `:MATH:OPERator SQRT` |  | yes |
| `Set_Math_Operator_SUBT` | `:MATH:OPERator SUBT` |  | yes |
| `Set_Math_Operator_XOR` | `:MATH:OPERator XOR` |  | yes |
| `Set_Math_Option_Ascale` | `:MATH:OPTion:ASCale <value>` | bool | yes |
| `Set_Math_Option_Ascale_OFF` | `:MATH:OPTion:ASCale OFF` |  | yes |
| `Set_Math_Option_Ascale_ON` | `:MATH:OPTion:ASCale ON` |  | yes |
| `Set_Math_Option_Distance` | `:MATH:OPTion:DIStance <value>` | integer | yes |
| `Set_Math_Option_Endian` | `:MATH:OPTion:END <value>` | unknown | yes |
| `Set_Math_Option_Fx_Operator` | `:MATH:OPTion:FX:OPERator <value>` | enum | yes |
| `Set_Math_Option_Fx_Operator_ADD` | `:MATH:OPTion:FX:OPERator ADD` |  | yes |
| `Set_Math_Option_Fx_Operator_DIV` | `:MATH:OPTion:FX:OPERator DIV` |  | yes |
| `Set_Math_Option_Fx_Operator_MULT` | `:MATH:OPTion:FX:OPERator MULT` |  | yes |
| `Set_Math_Option_Fx_Operator_SUBT` | `:MATH:OPTion:FX:OPERator SUBT` |  | yes |
| `Set_Math_Option_Fx_Source` | `:MATH:OPTion:FX:SOURce<chan> <value>` | enum | yes |
| `Set_Math_Option_Invert` | `:MATH:OPTion:INVert <value>` | bool | yes |
| `Set_Math_Option_Invert_OFF` | `:MATH:OPTion:INVert OFF` |  | yes |
| `Set_Math_Option_Invert_ON` | `:MATH:OPTion:INVert ON` |  | yes |
| `Set_Math_Option_Sensitivity` | `:MATH:OPTion:SENSitivity <value>` | numeric | yes |
| `Set_Math_Option_Start` | `:MATH:OPTion:STARt <value>` | integer | yes |
| `Set_Math_Option_Threshold` | `:MATH:OPTion:THReshold<chan> <value>` | numeric | yes |
| `Set_Math_Scale` | `:MATH:SCALe <value>` | numeric | yes |
| `Set_Math_Source` | `:MATH:SOURce<chan> <value>` | enum | yes |
| `Set_Measure_Adisplay` | `:MEASure:ADISplay <value>` | bool | yes |
| `Set_Measure_Adisplay_OFF` | `:MEASure:ADISplay OFF` |  | yes |
| `Set_Measure_Adisplay_ON` | `:MEASure:ADISplay ON` |  | yes |
| `Set_Measure_Amsource` | `:MEASure:AMSource <value>` | enum | yes |
| `Set_Measure_Amsource_CHAN1` | `:MEASure:AMSource CHAN1` |  | yes |
| `Set_Measure_Amsource_CHAN2` | `:MEASure:AMSource CHAN2` |  | yes |
| `Set_Measure_Amsource_CHAN3` | `:MEASure:AMSource CHAN3` |  | yes |
| `Set_Measure_Amsource_CHAN4` | `:MEASure:AMSource CHAN4` |  | yes |
| `Set_Measure_Amsource_MATH` | `:MEASure:AMSource MATH` |  | yes |
| `Set_Measure_Counter_Source` | `:MEASure:COUNter:SOURce <value>` | enum | yes |
| `Set_Measure_Counter_Source_CHAN1` | `:MEASure:COUNter:SOURce CHAN1` |  | yes |
| `Set_Measure_Counter_Source_CHAN2` | `:MEASure:COUNter:SOURce CHAN2` |  | yes |
| `Set_Measure_Counter_Source_CHAN3` | `:MEASure:COUNter:SOURce CHAN3` |  | yes |
| `Set_Measure_Counter_Source_CHAN4` | `:MEASure:COUNter:SOURce CHAN4` |  | yes |
| `Set_Measure_Counter_Source_D0` | `:MEASure:COUNter:SOURce D0` |  | yes |
| `Set_Measure_Counter_Source_D1` | `:MEASure:COUNter:SOURce D1` |  | yes |
| `Set_Measure_Counter_Source_D10` | `:MEASure:COUNter:SOURce D10` |  | yes |
| `Set_Measure_Counter_Source_D11` | `:MEASure:COUNter:SOURce D11` |  | yes |
| `Set_Measure_Counter_Source_D12` | `:MEASure:COUNter:SOURce D12` |  | yes |
| `Set_Measure_Counter_Source_D13` | `:MEASure:COUNter:SOURce D13` |  | yes |
| `Set_Measure_Counter_Source_D14` | `:MEASure:COUNter:SOURce D14` |  | yes |
| `Set_Measure_Counter_Source_D15` | `:MEASure:COUNter:SOURce D15` |  | yes |
| `Set_Measure_Counter_Source_D2` | `:MEASure:COUNter:SOURce D2` |  | yes |
| `Set_Measure_Counter_Source_D3` | `:MEASure:COUNter:SOURce D3` |  | yes |
| `Set_Measure_Counter_Source_D4` | `:MEASure:COUNter:SOURce D4` |  | yes |
| `Set_Measure_Counter_Source_D5` | `:MEASure:COUNter:SOURce D5` |  | yes |
| `Set_Measure_Counter_Source_D6` | `:MEASure:COUNter:SOURce D6` |  | yes |
| `Set_Measure_Counter_Source_D7` | `:MEASure:COUNter:SOURce D7` |  | yes |
| `Set_Measure_Counter_Source_D8` | `:MEASure:COUNter:SOURce D8` |  | yes |
| `Set_Measure_Counter_Source_D9` | `:MEASure:COUNter:SOURce D9` |  | yes |
| `Set_Measure_Counter_Source_OFF` | `:MEASure:COUNter:SOURce OFF` |  | yes |
| `Set_Measure_Source` | `:MEASure:SOURce <source>` | enum |  |
| `Set_Measure_Source_CHAN1` | `:MEASure:SOURce CHAN1` |  | yes |
| `Set_Measure_Source_CHAN2` | `:MEASure:SOURce CHAN2` |  | yes |
| `Set_Measure_Source_CHAN3` | `:MEASure:SOURce CHAN3` |  | yes |
| `Set_Measure_Source_CHAN4` | `:MEASure:SOURce CHAN4` |  | yes |
| `Set_Measure_Source_D0` | `:MEASure:SOURce D0` |  | yes |
| `Set_Measure_Source_D1` | `:MEASure:SOURce D1` |  | yes |
| `Set_Measure_Source_D10` | `:MEASure:SOURce D10` |  | yes |
| `Set_Measure_Source_D11` | `:MEASure:SOURce D11` |  | yes |
| `Set_Measure_Source_D12` | `:MEASure:SOURce D12` |  | yes |
| `Set_Measure_Source_D13` | `:MEASure:SOURce D13` |  | yes |
| `Set_Measure_Source_D14` | `:MEASure:SOURce D14` |  | yes |
| `Set_Measure_Source_D15` | `:MEASure:SOURce D15` |  | yes |
| `Set_Measure_Source_D2` | `:MEASure:SOURce D2` |  | yes |
| `Set_Measure_Source_D3` | `:MEASure:SOURce D3` |  | yes |
| `Set_Measure_Source_D4` | `:MEASure:SOURce D4` |  | yes |
| `Set_Measure_Source_D5` | `:MEASure:SOURce D5` |  | yes |
| `Set_Measure_Source_D6` | `:MEASure:SOURce D6` |  | yes |
| `Set_Measure_Source_D7` | `:MEASure:SOURce D7` |  | yes |
| `Set_Measure_Source_D8` | `:MEASure:SOURce D8` |  | yes |
| `Set_Measure_Source_D9` | `:MEASure:SOURce D9` |  | yes |
| `Set_Measure_Source_MATH` | `:MEASure:SOURce MATH` |  | yes |
| `Show_Statistics` | `:MEASure:STATistic:DISPlay <state>` | bool |  |
| `Show_Statistics_OFF` | `:MEASure:STATistic:DISPlay OFF` |  | yes |
| `Show_Statistics_ON` | `:MEASure:STATistic:DISPlay ON` |  | yes |
| `Set_Measure_Statistic_Item` | `:MEASure:STATistic:ITEM <value>` | enum | yes |
| `Set_Measure_Statistic_Item_FDEL` | `:MEASure:STATistic:ITEM FDEL` |  | yes |
| `Set_Measure_Statistic_Item_FPH` | `:MEASure:STATistic:ITEM FPH` |  | yes |
| `Set_Measure_Statistic_Item_FREQ` | `:MEASure:STATistic:ITEM FREQ` |  | yes |
| `Set_Measure_Statistic_Item_FTIM` | `:MEASure:STATistic:ITEM FTIM` |  | yes |
| `Set_Measure_Statistic_Item_MAR` | `:MEASure:STATistic:ITEM MAR` |  | yes |
| `Set_Measure_Statistic_Item_MPAR` | `:MEASure:STATistic:ITEM MPAR` |  | yes |
| `Set_Measure_Statistic_Item_NDUT` | `:MEASure:STATistic:ITEM NDUT` |  | yes |
| `Set_Measure_Statistic_Item_NEDG` | `:MEASure:STATistic:ITEM NEDG` |  | yes |
| `Set_Measure_Statistic_Item_NPUL` | `:MEASure:STATistic:ITEM NPUL` |  | yes |
| `Set_Measure_Statistic_Item_NSLEW` | `:MEASure:STATistic:ITEM NSLEW` |  | yes |
| `Set_Measure_Statistic_Item_NWID` | `:MEASure:STATistic:ITEM NWID` |  | yes |
| `Set_Measure_Statistic_Item_OVER` | `:MEASure:STATistic:ITEM OVER` |  | yes |
| `Set_Measure_Statistic_Item_PDUT` | `:MEASure:STATistic:ITEM PDUT` |  | yes |
| `Set_Measure_Statistic_Item_PEDG` | `:MEASure:STATistic:ITEM PEDG` |  | yes |
| `Set_Measure_Statistic_Item_PER` | `:MEASure:STATistic:ITEM PER` |  | yes |
| `Set_Measure_Statistic_Item_PPUL` | `:MEASure:STATistic:ITEM PPUL` |  | yes |
| `Set_Measure_Statistic_Item_PRES` | `:MEASure:STATistic:ITEM PRES` |  | yes |
| `Set_Measure_Statistic_Item_PSLEW` | `:MEASure:STATistic:ITEM PSLEW` |  | yes |
| `Set_Measure_Statistic_Item_PVRMS` | `:MEASure:STATistic:ITEM PVRMS` |  | yes |
| `Set_Measure_Statistic_Item_PWID` | `:MEASure:STATistic:ITEM PWID` |  | yes |
| `Set_Measure_Statistic_Item_RDEL` | `:MEASure:STATistic:ITEM RDEL` |  | yes |
| `Set_Measure_Statistic_Item_RPH` | `:MEASure:STATistic:ITEM RPH` |  | yes |
| `Set_Measure_Statistic_Item_RTIM` | `:MEASure:STATistic:ITEM RTIM` |  | yes |
| `Set_Measure_Statistic_Item_TVMAX` | `:MEASure:STATistic:ITEM TVMAX` |  | yes |
| `Set_Measure_Statistic_Item_TVMIN` | `:MEASure:STATistic:ITEM TVMIN` |  | yes |
| `Set_Measure_Statistic_Item_VAMP` | `:MEASure:STATistic:ITEM VAMP` |  | yes |
| `Set_Measure_Statistic_Item_VARI` | `:MEASure:STATistic:ITEM VARI` |  | yes |
| `Set_Measure_Statistic_Item_VAVG` | `:MEASure:STATistic:ITEM VAVG` |  | yes |
| `Set_Measure_Statistic_Item_VBAS` | `:MEASure:STATistic:ITEM VBAS` |  | yes |
| `Set_Measure_Statistic_Item_VLOW` | `:MEASure:STATistic:ITEM VLOW` |  | yes |
| `Set_Measure_Statistic_Item_VMAX` | `:MEASure:STATistic:ITEM VMAX` |  | yes |
| `Set_Measure_Statistic_Item_VMID` | `:MEASure:STATistic:ITEM VMID` |  | yes |
| `Set_Measure_Statistic_Item_VMIN` | `:MEASure:STATistic:ITEM VMIN` |  | yes |
| `Set_Measure_Statistic_Item_VPP` | `:MEASure:STATistic:ITEM VPP` |  | yes |
| `Set_Measure_Statistic_Item_VRMS` | `:MEASure:STATistic:ITEM VRMS` |  | yes |
| `Set_Measure_Statistic_Item_VTOP` | `:MEASure:STATistic:ITEM VTOP` |  | yes |
| `Set_Measure_Statistic_Item_VUP` | `:MEASure:STATistic:ITEM VUP` |  | yes |
| `Set_Measure_Statistic_Mode` | `:MEASure:STATistic:MODE <value>` | enum | yes |
| `Set_Measure_Statistic_Mode_DIFF` | `:MEASure:STATistic:MODE DIFF` |  | yes |
| `Set_Measure_Statistic_Mode_EXTR` | `:MEASure:STATistic:MODE EXTR` |  | yes |
| `Set_Mod_Am` | `:MOD:AM <value>` | unknown | yes |
| `Set_Mod_Am_Depth` | `:MOD:AM:DEPTh <value>` | unknown | yes |
| `Set_Mod_Am_Internal_Frequency` | `:MOD:AM:INTernal:FREQuency <value>` | unknown | yes |
| `Set_Mod_Am_Internal_Function` | `:MOD:AM:INTernal:FUNCtion <value>` | enum | yes |
| `Set_Mod_Am_Internal_Function_NOIS` | `:MOD:AM:INTernal:FUNCtion NOIS` |  | yes |
| `Set_Mod_Am_Internal_Function_RAMP` | `:MOD:AM:INTernal:FUNCtion RAMP` |  | yes |
| `Set_Mod_Am_Internal_Function_SIN` | `:MOD:AM:INTernal:FUNCtion SIN` |  | yes |
| `Set_Mod_Am_Internal_Function_SQU` | `:MOD:AM:INTernal:FUNCtion SQU` |  | yes |
| `Set_Mod_Fm` | `:MOD:FM <value>` | unknown | yes |
| `Set_Mod_Fm_Deviation` | `:MOD:FM:DEVIation <value>` | unknown | yes |
| `Set_Mod_Fm_Internal_Frequency` | `:MOD:FM:INTernal:FREQuency <value>` | unknown | yes |
| `Set_Mod_Fm_Internal_Function` | `:MOD:FM:INTernal:FUNCtion <value>` | enum | yes |
| `Set_Mod_Fm_Internal_Function_NOIS` | `:MOD:FM:INTernal:FUNCtion NOIS` |  | yes |
| `Set_Mod_Fm_Internal_Function_RAMP` | `:MOD:FM:INTernal:FUNCtion RAMP` |  | yes |
| `Set_Mod_Fm_Internal_Function_SIN` | `:MOD:FM:INTernal:FUNCtion SIN` |  | yes |
| `Set_Mod_Fm_Internal_Function_SQU` | `:MOD:FM:INTernal:FUNCtion SQU` |  | yes |
| `Set_Mod_Statistic` | `:MOD:STATe <value>` | bool | yes |
| `Set_Mod_Statistic_OFF` | `:MOD:STATe OFF` |  | yes |
| `Set_Mod_Statistic_ON` | `:MOD:STATe ON` |  | yes |
| `Set_Mod_Type` | `:MOD:TYPe <value>` | enum | yes |
| `Set_Mod_Type_AM` | `:MOD:TYPe AM` |  | yes |
| `Set_Mod_Type_FM` | `:MOD:TYPe FM` |  | yes |
| `Set_Output_Impedance` | `:OUTPut:IMPedance <value>` | enum | yes |
| `Set_Output_Impedance_FIFT` | `:OUTPut:IMPedance FIFT` |  | yes |
| `Set_Output_Impedance_OMEG` | `:OUTPut:IMPedance OMEG` |  | yes |
| `Set_Phase_Adjust` | `:PHASe:ADJust <value>` | unknown | yes |
| `Set_Pulse_Dcycle` | `:PULSe:DCYCle <value>` | numeric | yes |
| `Set_Reference_Color` | `:REFerence1:COLor <value>` | enum | yes |
| `Set_Reference_Color_GRAY` | `:REFerence1:COLor GRAY` |  | yes |
| `Set_Reference_Color_GREE` | `:REFerence1:COLor GREE` |  | yes |
| `Set_Reference_Color_LBL` | `:REFerence1:COLor LBL` |  | yes |
| `Set_Reference_Color_MAG` | `:REFerence1:COLor MAG` |  | yes |
| `Set_Reference_Color_ORAN` | `:REFerence1:COLor ORAN` |  | yes |
| `Set_Reference_Enable` | `:REFerence1:ENABle <value>` | bool | yes |
| `Set_Reference_Enable_OFF` | `:REFerence1:ENABle OFF` |  | yes |
| `Set_Reference_Enable_ON` | `:REFerence1:ENABle ON` |  | yes |
| `Set_Reference_Source` | `:REFerence1:SOURce <value>` | enum | yes |
| `Set_Reference_Source_CHAN1` | `:REFerence1:SOURce CHAN1` |  | yes |
| `Set_Reference_Source_CHAN2` | `:REFerence1:SOURce CHAN2` |  | yes |
| `Set_Reference_Source_CHAN3` | `:REFerence1:SOURce CHAN3` |  | yes |
| `Set_Reference_Source_CHAN4` | `:REFerence1:SOURce CHAN4` |  | yes |
| `Set_Reference_Source_D0` | `:REFerence1:SOURce D0` |  | yes |
| `Set_Reference_Source_D1` | `:REFerence1:SOURce D1` |  | yes |
| `Set_Reference_Source_D10` | `:REFerence1:SOURce D10` |  | yes |
| `Set_Reference_Source_D11` | `:REFerence1:SOURce D11` |  | yes |
| `Set_Reference_Source_D12` | `:REFerence1:SOURce D12` |  | yes |
| `Set_Reference_Source_D13` | `:REFerence1:SOURce D13` |  | yes |
| `Set_Reference_Source_D14` | `:REFerence1:SOURce D14` |  | yes |
| `Set_Reference_Source_D15` | `:REFerence1:SOURce D15` |  | yes |
| `Set_Reference_Source_D2` | `:REFerence1:SOURce D2` |  | yes |
| `Set_Reference_Source_D3` | `:REFerence1:SOURce D3` |  | yes |
| `Set_Reference_Source_D4` | `:REFerence1:SOURce D4` |  | yes |
| `Set_Reference_Source_D5` | `:REFerence1:SOURce D5` |  | yes |
| `Set_Reference_Source_D6` | `:REFerence1:SOURce D6` |  | yes |
| `Set_Reference_Source_D7` | `:REFerence1:SOURce D7` |  | yes |
| `Set_Reference_Source_D8` | `:REFerence1:SOURce D8` |  | yes |
| `Set_Reference_Source_D9` | `:REFerence1:SOURce D9` |  | yes |
| `Set_Reference_Source_MATH` | `:REFerence1:SOURce MATH` |  | yes |
| `Set_Reference_Voffset` | `:REFerence1:VOFFset <value>` | numeric | yes |
| `Set_Reference_Vscale` | `:REFerence1:VSCale <value>` | numeric | yes |
| `Set_Reference_Display` | `:REFerence:DISPlay <value>` | bool | yes |
| `Set_Reference_Display_OFF` | `:REFerence:DISPlay OFF` |  | yes |
| `Set_Reference_Display_ON` | `:REFerence:DISPlay ON` |  | yes |
| `Set_Storage_Image_Color` | `:STORage:IMAGe:COLor <value>` | bool | yes |
| `Set_Storage_Image_Color_OFF` | `:STORage:IMAGe:COLor OFF` |  | yes |
| `Set_Storage_Image_Color_ON` | `:STORage:IMAGe:COLor ON` |  | yes |
| `Set_Storage_Image_Invert` | `:STORage:IMAGe:INVERT <value>` | bool | yes |
| `Set_Storage_Image_Invert_OFF` | `:STORage:IMAGe:INVERT OFF` |  | yes |
| `Set_Storage_Image_Invert_ON` | `:STORage:IMAGe:INVERT ON` |  | yes |
| `Set_System_Autoscale` | `:SYSTem:AUToscale <value>` | bool | yes |
| `Set_System_Autoscale_OFF` | `:SYSTem:AUToscale OFF` |  | yes |
| `Set_System_Autoscale_ON` | `:SYSTem:AUToscale ON` |  | yes |
| `Set_System_Beeper` | `:SYSTem:BEEPer <value>` | bool | yes |
| `Set_System_Beeper_OFF` | `:SYSTem:BEEPer OFF` |  | yes |
| `Set_System_Beeper_ON` | `:SYSTem:BEEPer ON` |  | yes |
| `Set_System_Language` | `:SYSTem:LANGuage <value>` | enum | yes |
| `Set_System_Language_ENGL` | `:SYSTem:LANGuage ENGL` |  | yes |
| `Set_System_Language_FREN` | `:SYSTem:LANGuage FREN` |  | yes |
| `Set_System_Language_GERM` | `:SYSTem:LANGuage GERM` |  | yes |
| `Set_System_Language_JAPA` | `:SYSTem:LANGuage JAPA` |  | yes |
| `Set_System_Language_KOR` | `:SYSTem:LANGuage KOR` |  | yes |
| `Set_System_Language_POL` | `:SYSTem:LANGuage POL` |  | yes |
| `Set_System_Language_PORT` | `:SYSTem:LANGuage PORT` |  | yes |
| `Set_System_Language_RUSS` | `:SYSTem:LANGuage RUSS` |  | yes |
| `Set_System_Language_SCH` | `:SYSTem:LANGuage SCH` |  | yes |
| `Set_System_Language_TCH` | `:SYSTem:LANGuage TCH` |  | yes |
| `Set_System_Locked` | `:SYSTem:LOCKed <value>` | bool | yes |
| `Set_System_Locked_OFF` | `:SYSTem:LOCKed OFF` |  | yes |
| `Set_System_Locked_ON` | `:SYSTem:LOCKed ON` |  | yes |
| `Set_System_Pon` | `:SYSTem:PON <value>` | enum | yes |
| `Set_System_Pon_DEF` | `:SYSTem:PON DEF` |  | yes |
| `Set_System_Pon_LAT` | `:SYSTem:PON LAT` |  | yes |
| `Set_Timebase_Delay_Enable` | `:TIMebase:DELay:ENABle <value>` | bool | yes |
| `Set_Timebase_Delay_Enable_OFF` | `:TIMebase:DELay:ENABle OFF` |  | yes |
| `Set_Timebase_Delay_Enable_ON` | `:TIMebase:DELay:ENABle ON` |  | yes |
| `Set_Timebase_Delay_Offset` | `:TIMebase:DELay:OFFSet <value>` | numeric | yes |
| `Set_Timebase_Delay_Scale` | `:TIMebase:DELay:SCALe <value>` | numeric | yes |
| `Set_Timebase_Delay` | `:TIMebase:MAIN:OFFSet <delay>` | numeric | yes |
| `Time_Offset` | `:TIMebase:MAIN:OFFSet <offset>` | numeric |  |
| `Time_Scale` | `:TIMebase:MAIN:SCALe <scale>` | numeric |  |
| `Set_Timebase_Mode` | `:TIMebase:MODE <mode>` | enum |  |
| `Set_Timebase_Mode_MAIN` | `:TIMebase:MODE MAIN` |  | yes |
| `Set_Timebase_Mode_ROLL` | `:TIMebase:MODE ROLL` |  | yes |
| `Set_Timebase_Mode_XY` | `:TIMebase:MODE XY` |  | yes |
| `Set_Timebase_Offset` | `:TIMebase:OFFSet <offset>` | numeric |  |
| `Set_Timebase_Scale` | `:TIMebase:SCALe <scale>` | numeric |  |
| `Set_Trigger_Coupling` | `:TRIGger:COUPling <value>` | enum | yes |
| `Set_Trigger_Coupling_AC` | `:TRIGger:COUPling AC` |  | yes |
| `Set_Trigger_Coupling_DC` | `:TRIGger:COUPling DC` |  | yes |
| `Set_Trigger_Coupling_HFR` | `:TRIGger:COUPling HFR` |  | yes |
| `Set_Trigger_Coupling_LFR` | `:TRIGger:COUPling LFR` |  | yes |
| `Set_Trigger_Delay_Sa` | `:TRIGger:DELay:SA <value>` | enum | yes |
| `Set_Trigger_Delay_Sa_CHAN1` | `:TRIGger:DELay:SA CHAN1` |  | yes |
| `Set_Trigger_Delay_Sa_CHAN2` | `:TRIGger:DELay:SA CHAN2` |  | yes |
| `Set_Trigger_Delay_Sa_CHAN3` | `:TRIGger:DELay:SA CHAN3` |  | yes |
| `Set_Trigger_Delay_Sa_CHAN4` | `:TRIGger:DELay:SA CHAN4` |  | yes |
| `Set_Trigger_Delay_Sb` | `:TRIGger:DELay:SB <value>` | enum | yes |
| `Set_Trigger_Delay_Sb_CHAN1` | `:TRIGger:DELay:SB CHAN1` |  | yes |
| `Set_Trigger_Delay_Sb_CHAN2` | `:TRIGger:DELay:SB CHAN2` |  | yes |
| `Set_Trigger_Delay_Sb_CHAN3` | `:TRIGger:DELay:SB CHAN3` |  | yes |
| `Set_Trigger_Delay_Sb_CHAN4` | `:TRIGger:DELay:SB CHAN4` |  | yes |
| `Set_Trigger_Delay_Slopa` | `:TRIGger:DELay:SLOPA <value>` | enum | yes |
| `Set_Trigger_Delay_Slopa_NEG` | `:TRIGger:DELay:SLOPA NEG` |  | yes |
| `Set_Trigger_Delay_Slopa_POS` | `:TRIGger:DELay:SLOPA POS` |  | yes |
| `Set_Trigger_Delay_Slopb` | `:TRIGger:DELay:SLOPB <value>` | enum | yes |
| `Set_Trigger_Delay_Slopb_NEG` | `:TRIGger:DELay:SLOPB NEG` |  | yes |
| `Set_Trigger_Delay_Slopb_POS` | `:TRIGger:DELay:SLOPB POS` |  | yes |
| `Set_Trigger_Delay_Tlower` | `:TRIGger:DELay:TLOWer <value>` | numeric | yes |
| `Set_Trigger_Delay_Tupper` | `:TRIGger:DELay:TUPPer <value>` | numeric | yes |
| `Set_Trigger_Delay_Type` | `:TRIGger:DELay:TYPe <value>` | enum | yes |
| `Set_Trigger_Delay_Type_GLES` | `:TRIGger:DELay:TYPe GLES` |  | yes |
| `Set_Trigger_Delay_Type_GOUT` | `:TRIGger:DELay:TYPe GOUT` |  | yes |
| `Set_Trigger_Delay_Type_GRE` | `:TRIGger:DELay:TYPe GRE` |  | yes |
| `Set_Trigger_Delay_Type_LESS` | `:TRIGger:DELay:TYPe LESS` |  | yes |
| `Set_Trigger_Duration_Source` | `:TRIGger:DURATion:SOURce <value>` | enum | yes |
| `Set_Trigger_Duration_Source_CHAN1` | `:TRIGger:DURATion:SOURce CHAN1` |  | yes |
| `Set_Trigger_Duration_Source_CHAN2` | `:TRIGger:DURATion:SOURce CHAN2` |  | yes |
| `Set_Trigger_Duration_Source_CHAN3` | `:TRIGger:DURATion:SOURce CHAN3` |  | yes |
| `Set_Trigger_Duration_Source_CHAN4` | `:TRIGger:DURATion:SOURce CHAN4` |  | yes |
| `Set_Trigger_Duration_Source_D0` | `:TRIGger:DURATion:SOURce D0` |  | yes |
| `Set_Trigger_Duration_Source_D1` | `:TRIGger:DURATion:SOURce D1` |  | yes |
| `Set_Trigger_Duration_Source_D10` | `:TRIGger:DURATion:SOURce D10` |  | yes |
| `Set_Trigger_Duration_Source_D11` | `:TRIGger:DURATion:SOURce D11` |  | yes |
| `Set_Trigger_Duration_Source_D12` | `:TRIGger:DURATion:SOURce D12` |  | yes |
| `Set_Trigger_Duration_Source_D13` | `:TRIGger:DURATion:SOURce D13` |  | yes |
| `Set_Trigger_Duration_Source_D14` | `:TRIGger:DURATion:SOURce D14` |  | yes |
| `Set_Trigger_Duration_Source_D15` | `:TRIGger:DURATion:SOURce D15` |  | yes |
| `Set_Trigger_Duration_Source_D2` | `:TRIGger:DURATion:SOURce D2` |  | yes |
| `Set_Trigger_Duration_Source_D3` | `:TRIGger:DURATion:SOURce D3` |  | yes |
| `Set_Trigger_Duration_Source_D4` | `:TRIGger:DURATion:SOURce D4` |  | yes |
| `Set_Trigger_Duration_Source_D5` | `:TRIGger:DURATion:SOURce D5` |  | yes |
| `Set_Trigger_Duration_Source_D6` | `:TRIGger:DURATion:SOURce D6` |  | yes |
| `Set_Trigger_Duration_Source_D7` | `:TRIGger:DURATion:SOURce D7` |  | yes |
| `Set_Trigger_Duration_Source_D8` | `:TRIGger:DURATion:SOURce D8` |  | yes |
| `Set_Trigger_Duration_Source_D9` | `:TRIGger:DURATion:SOURce D9` |  | yes |
| `Set_Trigger_Duration_Tlower` | `:TRIGger:DURATion:TLOWer <value>` | numeric | yes |
| `Set_Trigger_Duration_Tupper` | `:TRIGger:DURATion:TUPPer <value>` | numeric | yes |
| `Set_Trigger_Duration_Type` | `:TRIGger:DURATion:TYPe <value>` | enum | yes |
| `Set_Trigger_Duration_Type_H` | `:TRIGger:DURATion:TYPe H` |  | yes |
| `Set_Trigger_Duration_Type_L` | `:TRIGger:DURATion:TYPe L` |  | yes |
| `Set_Trigger_Duration_Type_X` | `:TRIGger:DURATion:TYPe X` |  | yes |
| `Set_Trigger_Duration_When` | `:TRIGger:DURATion:WHEN <value>` | enum | yes |
| `Set_Trigger_Duration_When_GLES` | `:TRIGger:DURATion:WHEN GLES` |  | yes |
| `Set_Trigger_Duration_When_GRE` | `:TRIGger:DURATion:WHEN GRE` |  | yes |
| `Set_Trigger_Duration_When_LESS` | `:TRIGger:DURATion:WHEN LESS` |  | yes |
| `Set_Edge_Level` | `:TRIGger:EDGe:LEVel <level>` | numeric |  |
| `Set_Trigger_Level` | `:TRIGger:EDGe:LEVel <level>` | numeric | yes |
| `Trigger_Level` | `:TRIGger:EDGe:LEVel <level>` | numeric |  |
| `Set_Edge_Slope` | `:TRIGger:EDGe:SLOPe <slope>` | enum |  |
| `Set_Edge_Slope_NEG` | `:TRIGger:EDGe:SLOPe NEG` |  | yes |
| `Set_Edge_Slope_POS` | `:TRIGger:EDGe:SLOPe POS` |  | yes |
| `Set_Edge_Slope_RFAL` | `:TRIGger:EDGe:SLOPe RFAL` |  | yes |
| `Set_Edge_Source` | `:TRIGger:EDGe:SOURce <source>` | enum |  |
| `Trigger_Source` | `:TRIGger:EDGe:SOURce <source>` | enum |  |
| `Set_Edge_Source_AC` | `:TRIGger:EDGe:SOURce AC` |  | yes |
| `Trigger_Source_AC` | `:TRIGger:EDGe:SOURce AC` |  | yes |
| `Set_Edge_Source_CHAN1` | `:TRIGger:EDGe:SOURce CHAN1` |  | yes |
| `Trigger_Source_CHAN1` | `:TRIGger:EDGe:SOURce CHAN1` |  | yes |
| `Set_Edge_Source_CHAN2` | `:TRIGger:EDGe:SOURce CHAN2` |  | yes |
| `Trigger_Source_CHAN2` | `:TRIGger:EDGe:SOURce CHAN2` |  | yes |
| `Set_Edge_Source_CHAN3` | `:TRIGger:EDGe:SOURce CHAN3` |  | yes |
| `Trigger_Source_CHAN3` | `:TRIGger:EDGe:SOURce CHAN3` |  | yes |
| `Set_Edge_Source_CHAN4` | `:TRIGger:EDGe:SOURce CHAN4` |  | yes |
| `Trigger_Source_CHAN4` | `:TRIGger:EDGe:SOURce CHAN4` |  | yes |
| `Set_Edge_Source_D0` | `:TRIGger:EDGe:SOURce D0` |  | yes |
| `Trigger_Source_D0` | `:TRIGger:EDGe:SOURce D0` |  | yes |
| `Set_Edge_Source_D1` | `:TRIGger:EDGe:SOURce D1` |  | yes |
| `Trigger_Source_D1` | `:TRIGger:EDGe:SOURce D1` |  | yes |
| `Set_Edge_Source_D10` | `:TRIGger:EDGe:SOURce D10` |  | yes |
| `Trigger_Source_D10` | `:TRIGger:EDGe:SOURce D10` |  | yes |
| `Set_Edge_Source_D11` | `:TRIGger:EDGe:SOURce D11` |  | yes |
| `Trigger_Source_D11` | `:TRIGger:EDGe:SOURce D11` |  | yes |
| `Set_Edge_Source_D12` | `:TRIGger:EDGe:SOURce D12` |  | yes |
| `Trigger_Source_D12` | `:TRIGger:EDGe:SOURce D12` |  | yes |
| `Set_Edge_Source_D13` | `:TRIGger:EDGe:SOURce D13` |  | yes |
| `Trigger_Source_D13` | `:TRIGger:EDGe:SOURce D13` |  | yes |
| `Set_Edge_Source_D14` | `:TRIGger:EDGe:SOURce D14` |  | yes |
| `Trigger_Source_D14` | `:TRIGger:EDGe:SOURce D14` |  | yes |
| `Set_Edge_Source_D15` | `:TRIGger:EDGe:SOURce D15` |  | yes |
| `Trigger_Source_D15` | `:TRIGger:EDGe:SOURce D15` |  | yes |
| `Set_Edge_Source_D2` | `:TRIGger:EDGe:SOURce D2` |  | yes |
| `Trigger_Source_D2` | `:TRIGger:EDGe:SOURce D2` |  | yes |
| `Set_Edge_Source_D3` | `:TRIGger:EDGe:SOURce D3` |  | yes |
| `Trigger_Source_D3` | `:TRIGger:EDGe:SOURce D3` |  | yes |
| `Set_Edge_Source_D4` | `:TRIGger:EDGe:SOURce D4` |  | yes |
| `Trigger_Source_D4` | `:TRIGger:EDGe:SOURce D4` |  | yes |
| `Set_Edge_Source_D5` | `:TRIGger:EDGe:SOURce D5` |  | yes |
| `Trigger_Source_D5` | `:TRIGger:EDGe:SOURce D5` |  | yes |
| `Set_Edge_Source_D6` | `:TRIGger:EDGe:SOURce D6` |  | yes |
| `Trigger_Source_D6` | `:TRIGger:EDGe:SOURce D6` |  | yes |
| `Set_Edge_Source_D7` | `:TRIGger:EDGe:SOURce D7` |  | yes |
| `Trigger_Source_D7` | `:TRIGger:EDGe:SOURce D7` |  | yes |
| `Set_Edge_Source_D8` | `:TRIGger:EDGe:SOURce D8` |  | yes |
| `Trigger_Source_D8` | `:TRIGger:EDGe:SOURce D8` |  | yes |
| `Set_Edge_Source_D9` | `:TRIGger:EDGe:SOURce D9` |  | yes |
| `Trigger_Source_D9` | `:TRIGger:EDGe:SOURce D9` |  | yes |
| `Set_Trigger_Holdoff` | `:TRIGger:HOLDoff <value>` | numeric | yes |
| `Set_Trigger_Iic_Address` | `:TRIGger:IIC:ADDRess <value>` | integer | yes |
| `Set_Trigger_Iic_Awidth_10` | `:TRIGger:IIC:AWIDth 10` |  | yes |
| `Set_Trigger_Iic_Awidth_7` | `:TRIGger:IIC:AWIDth 7` |  | yes |
| `Set_Trigger_Iic_Awidth_8` | `:TRIGger:IIC:AWIDth 8` |  | yes |
| `Set_Trigger_Iic_Awidth` | `:TRIGger:IIC:AWIDth <value>` | enum | yes |
| `Set_Trigger_Iic_Clevel` | `:TRIGger:IIC:CLEVel <value>` | numeric | yes |
| `Set_Trigger_Iic_Data` | `:TRIGger:IIC:DATA <value>` | integer | yes |
| `Set_Trigger_Iic_Direction` | `:TRIGger:IIC:DIRection <value>` | enum | yes |
| `Set_Trigger_Iic_Direction_READ` | `:TRIGger:IIC:DIRection READ` |  | yes |
| `Set_Trigger_Iic_Direction_RWR` | `:TRIGger:IIC:DIRection RWR` |  | yes |
| `Set_Trigger_Iic_Direction_WRIT` | `:TRIGger:IIC:DIRection WRIT` |  | yes |
| `Set_Trigger_Iic_Dlevel` | `:TRIGger:IIC:DLEVel <value>` | numeric | yes |
| `Set_Trigger_Iic_Scl` | `:TRIGger:IIC:SCL <value>` | enum | yes |
| `Set_Trigger_Iic_Scl_CHAN1` | `:TRIGger:IIC:SCL CHAN1` |  | yes |
| `Set_Trigger_Iic_Scl_CHAN2` | `:TRIGger:IIC:SCL CHAN2` |  | yes |
| `Set_Trigger_Iic_Scl_CHAN3` | `:TRIGger:IIC:SCL CHAN3` |  | yes |
| `Set_Trigger_Iic_Scl_CHAN4` | `:TRIGger:IIC:SCL CHAN4` |  | yes |
| `Set_Trigger_Iic_Scl_D0` | `:TRIGger:IIC:SCL D0` |  | yes |
| `Set_Trigger_Iic_Scl_D1` | `:TRIGger:IIC:SCL D1` |  | yes |
| `Set_Trigger_Iic_Scl_D10` | `:TRIGger:IIC:SCL D10` |  | yes |
| `Set_Trigger_Iic_Scl_D11` | `:TRIGger:IIC:SCL D11` |  | yes |
| `Set_Trigger_Iic_Scl_D12` | `:TRIGger:IIC:SCL D12` |  | yes |
| `Set_Trigger_Iic_Scl_D13` | `:TRIGger:IIC:SCL D13` |  | yes |
| `Set_Trigger_Iic_Scl_D14` | `:TRIGger:IIC:SCL D14` |  | yes |
| `Set_Trigger_Iic_Scl_D15` | `:TRIGger:IIC:SCL D15` |  | yes |
| `Set_Trigger_Iic_Scl_D2` | `:TRIGger:IIC:SCL D2` |  | yes |
| `Set_Trigger_Iic_Scl_D3` | `:TRIGger:IIC:SCL D3` |  | yes |
| `Set_Trigger_Iic_Scl_D4` | `:TRIGger:IIC:SCL D4` |  | yes |
| `Set_Trigger_Iic_Scl_D5` | `:TRIGger:IIC:SCL D5` |  | yes |
| `Set_Trigger_Iic_Scl_D6` | `:TRIGger:IIC:SCL D6` |  | yes |
| `Set_Trigger_Iic_Scl_D7` | `:TRIGger:IIC:SCL D7` |  | yes |
| `Set_Trigger_Iic_Scl_D8` | `:TRIGger:IIC:SCL D8` |  | yes |
| `Set_Trigger_Iic_Scl_D9` | `:TRIGger:IIC:SCL D9` |  | yes |
| `Set_Trigger_Iic_Sda` | `:TRIGger:IIC:SDA <value>` | enum | yes |
| `Set_Trigger_Iic_Sda_CHAN1` | `:TRIGger:IIC:SDA CHAN1` |  | yes |
| `Set_Trigger_Iic_Sda_CHAN2` | `:TRIGger:IIC:SDA CHAN2` |  | yes |
| `Set_Trigger_Iic_Sda_CHAN3` | `:TRIGger:IIC:SDA CHAN3` |  | yes |
| `Set_Trigger_Iic_Sda_CHAN4` | `:TRIGger:IIC:SDA CHAN4` |  | yes |
| `Set_Trigger_Iic_Sda_D0` | `:TRIGger:IIC:SDA D0` |  | yes |
| `Set_Trigger_Iic_Sda_D1` | `:TRIGger:IIC:SDA D1` |  | yes |
| `Set_Trigger_Iic_Sda_D10` | `:TRIGger:IIC:SDA D10` |  | yes |
| `Set_Trigger_Iic_Sda_D11` | `:TRIGger:IIC:SDA D11` |  | yes |
| `Set_Trigger_Iic_Sda_D12` | `:TRIGger:IIC:SDA D12` |  | yes |
| `Set_Trigger_Iic_Sda_D13` | `:TRIGger:IIC:SDA D13` |  | yes |
| `Set_Trigger_Iic_Sda_D14` | `:TRIGger:IIC:SDA D14` |  | yes |
| `Set_Trigger_Iic_Sda_D15` | `:TRIGger:IIC:SDA D15` |  | yes |
| `Set_Trigger_Iic_Sda_D2` | `:TRIGger:IIC:SDA D2` |  | yes |
| `Set_Trigger_Iic_Sda_D3` | `:TRIGger:IIC:SDA D3` |  | yes |
| `Set_Trigger_Iic_Sda_D4` | `:TRIGger:IIC:SDA D4` |  | yes |
| `Set_Trigger_Iic_Sda_D5` | `:TRIGger:IIC:SDA D5` |  | yes |
| `Set_Trigger_Iic_Sda_D6` | `:TRIGger:IIC:SDA D6` |  | yes |
| `Set_Trigger_Iic_Sda_D7` | `:TRIGger:IIC:SDA D7` |  | yes |
| `Set_Trigger_Iic_Sda_D8` | `:TRIGger:IIC:SDA D8` |  | yes |
| `Set_Trigger_Iic_Sda_D9` | `:TRIGger:IIC:SDA D9` |  | yes |
| `Set_Trigger_Iic_When` | `:TRIGger:IIC:WHEN <value>` | enum | yes |
| `Set_Trigger_Iic_When_ADAT` | `:TRIGger:IIC:WHEN ADAT` |  | yes |
| `Set_Trigger_Iic_When_ADDR` | `:TRIGger:IIC:WHEN ADDR` |  | yes |
| `Set_Trigger_Iic_When_DATA` | `:TRIGger:IIC:WHEN DATA` |  | yes |
| `Set_Trigger_Iic_When_NACK` | `:TRIGger:IIC:WHEN NACK` |  | yes |
| `Set_Trigger_Iic_When_REST` | `:TRIGger:IIC:WHEN REST` |  | yes |
| `Set_Trigger_Iic_When_STAR` | `:TRIGger:IIC:WHEN STAR` |  | yes |
| `Set_Trigger_Iic_When_STOP` | `:TRIGger:IIC:WHEN STOP` |  | yes |
| `Set_Trigger_Mode` | `:TRIGger:MODE <mode>` | enum |  |
| `Set_Trigger_Mode_DEL` | `:TRIGger:MODE DEL` |  | yes |
| `Set_Trigger_Mode_DUR` | `:TRIGger:MODE DUR` |  | yes |
| `Set_Trigger_Mode_EDGE` | `:TRIGger:MODE EDGE` |  | yes |
| `Set_Trigger_Mode_IIC` | `:TRIGger:MODE IIC` |  | yes |
| `Set_Trigger_Mode_NEDG` | `:TRIGger:MODE NEDG` |  | yes |
| `Set_Trigger_Mode_PATT` | `:TRIGger:MODE PATT` |  | yes |
| `Set_Trigger_Mode_PULS` | `:TRIGger:MODE PULS` |  | yes |
| `Set_Trigger_Mode_RS232` | `:TRIGger:MODE RS232` |  | yes |
| `Set_Trigger_Mode_RUNT` | `:TRIGger:MODE RUNT` |  | yes |
| `Set_Trigger_Mode_SHOL` | `:TRIGger:MODE SHOL` |  | yes |
| `Set_Trigger_Mode_SLOP` | `:TRIGger:MODE SLOP` |  | yes |
| `Set_Trigger_Mode_SPI` | `:TRIGger:MODE SPI` |  | yes |
| `Set_Trigger_Mode_TIM` | `:TRIGger:MODE TIM` |  | yes |
| `Set_Trigger_Mode_VID` | `:TRIGger:MODE VID` |  | yes |
| `Set_Trigger_Mode_WIND` | `:TRIGger:MODE WIND` |  | yes |
| `Set_Trigger_Nedge_Edge` | `:TRIGger:NEDGe:EDGE <value>` | integer | yes |
| `Set_Trigger_Nedge_Idle` | `:TRIGger:NEDGe:IDLE <value>` | numeric | yes |
| `Set_Trigger_Nedge_Level` | `:TRIGger:NEDGe:LEVel <value>` | numeric | yes |
| `Set_Trigger_Nedge_Slope` | `:TRIGger:NEDGe:SLOPe <value>` | enum | yes |
| `Set_Trigger_Nedge_Slope_NEG` | `:TRIGger:NEDGe:SLOPe NEG` |  | yes |
| `Set_Trigger_Nedge_Slope_POS` | `:TRIGger:NEDGe:SLOPe POS` |  | yes |
| `Set_Trigger_Nedge_Source` | `:TRIGger:NEDGe:SOURce <value>` | enum | yes |
| `Set_Trigger_Nedge_Source_CHAN1` | `:TRIGger:NEDGe:SOURce CHAN1` |  | yes |
| `Set_Trigger_Nedge_Source_CHAN2` | `:TRIGger:NEDGe:SOURce CHAN2` |  | yes |
| `Set_Trigger_Nedge_Source_CHAN3` | `:TRIGger:NEDGe:SOURce CHAN3` |  | yes |
| `Set_Trigger_Nedge_Source_CHAN4` | `:TRIGger:NEDGe:SOURce CHAN4` |  | yes |
| `Set_Trigger_Nedge_Source_D0` | `:TRIGger:NEDGe:SOURce D0` |  | yes |
| `Set_Trigger_Nedge_Source_D1` | `:TRIGger:NEDGe:SOURce D1` |  | yes |
| `Set_Trigger_Nedge_Source_D10` | `:TRIGger:NEDGe:SOURce D10` |  | yes |
| `Set_Trigger_Nedge_Source_D11` | `:TRIGger:NEDGe:SOURce D11` |  | yes |
| `Set_Trigger_Nedge_Source_D12` | `:TRIGger:NEDGe:SOURce D12` |  | yes |
| `Set_Trigger_Nedge_Source_D13` | `:TRIGger:NEDGe:SOURce D13` |  | yes |
| `Set_Trigger_Nedge_Source_D14` | `:TRIGger:NEDGe:SOURce D14` |  | yes |
| `Set_Trigger_Nedge_Source_D15` | `:TRIGger:NEDGe:SOURce D15` |  | yes |
| `Set_Trigger_Nedge_Source_D2` | `:TRIGger:NEDGe:SOURce D2` |  | yes |
| `Set_Trigger_Nedge_Source_D3` | `:TRIGger:NEDGe:SOURce D3` |  | yes |
| `Set_Trigger_Nedge_Source_D4` | `:TRIGger:NEDGe:SOURce D4` |  | yes |
| `Set_Trigger_Nedge_Source_D5` | `:TRIGger:NEDGe:SOURce D5` |  | yes |
| `Set_Trigger_Nedge_Source_D6` | `:TRIGger:NEDGe:SOURce D6` |  | yes |
| `Set_Trigger_Nedge_Source_D7` | `:TRIGger:NEDGe:SOURce D7` |  | yes |
| `Set_Trigger_Nedge_Source_D8` | `:TRIGger:NEDGe:SOURce D8` |  | yes |
| `Set_Trigger_Nedge_Source_D9` | `:TRIGger:NEDGe:SOURce D9` |  | yes |
| `Set_Trigger_Nreject` | `:TRIGger:NREJect <value>` | bool | yes |
| `Set_Trigger_Nreject_OFF` | `:TRIGger:NREJect OFF` |  | yes |
| `Set_Trigger_Nreject_ON` | `:TRIGger:NREJect ON` |  | yes |
| `Set_Trigger_Pattern_Level` | `:TRIGger:PATTern:LEVel <value>` | numeric | yes |
| `Set_Trigger_Pattern_Pattern` | `:TRIGger:PATTern:PATTern <value>` | enum | yes |
| `Set_Trigger_Pattern_Pattern_F` | `:TRIGger:PATTern:PATTern F` |  | yes |
| `Set_Trigger_Pattern_Pattern_H` | `:TRIGger:PATTern:PATTern H` |  | yes |
| `Set_Trigger_Pattern_Pattern_L` | `:TRIGger:PATTern:PATTern L` |  | yes |
| `Set_Trigger_Pattern_Pattern_R` | `:TRIGger:PATTern:PATTern R` |  | yes |
| `Set_Trigger_Pattern_Pattern_X` | `:TRIGger:PATTern:PATTern X` |  | yes |
| `Set_Trigger_Pulse_Level` | `:TRIGger:PULSe:LEVel <value>` | numeric | yes |
| `Set_Trigger_Pulse_Lwidth` | `:TRIGger:PULSe:LWIDth <value>` | numeric | yes |
| `Set_Trigger_Pulse_Source` | `:TRIGger:PULSe:SOURce <value>` | enum | yes |
| `Set_Trigger_Pulse_Source_CHAN1` | `:TRIGger:PULSe:SOURce CHAN1` |  | yes |
| `Set_Trigger_Pulse_Source_CHAN2` | `:TRIGger:PULSe:SOURce CHAN2` |  | yes |
| `Set_Trigger_Pulse_Source_CHAN3` | `:TRIGger:PULSe:SOURce CHAN3` |  | yes |
| `Set_Trigger_Pulse_Source_CHAN4` | `:TRIGger:PULSe:SOURce CHAN4` |  | yes |
| `Set_Trigger_Pulse_Source_D0` | `:TRIGger:PULSe:SOURce D0` |  | yes |
| `Set_Trigger_Pulse_Source_D1` | `:TRIGger:PULSe:SOURce D1` |  | yes |
| `Set_Trigger_Pulse_Source_D10` | `:TRIGger:PULSe:SOURce D10` |  | yes |
| `Set_Trigger_Pulse_Source_D11` | `:TRIGger:PULSe:SOURce D11` |  | yes |
| `Set_Trigger_Pulse_Source_D12` | `:TRIGger:PULSe:SOURce D12` |  | yes |
| `Set_Trigger_Pulse_Source_D13` | `:TRIGger:PULSe:SOURce D13` |  | yes |
| `Set_Trigger_Pulse_Source_D14` | `:TRIGger:PULSe:SOURce D14` |  | yes |
| `Set_Trigger_Pulse_Source_D15` | `:TRIGger:PULSe:SOURce D15` |  | yes |
| `Set_Trigger_Pulse_Source_D2` | `:TRIGger:PULSe:SOURce D2` |  | yes |
| `Set_Trigger_Pulse_Source_D3` | `:TRIGger:PULSe:SOURce D3` |  | yes |
| `Set_Trigger_Pulse_Source_D4` | `:TRIGger:PULSe:SOURce D4` |  | yes |
| `Set_Trigger_Pulse_Source_D5` | `:TRIGger:PULSe:SOURce D5` |  | yes |
| `Set_Trigger_Pulse_Source_D6` | `:TRIGger:PULSe:SOURce D6` |  | yes |
| `Set_Trigger_Pulse_Source_D7` | `:TRIGger:PULSe:SOURce D7` |  | yes |
| `Set_Trigger_Pulse_Source_D8` | `:TRIGger:PULSe:SOURce D8` |  | yes |
| `Set_Trigger_Pulse_Source_D9` | `:TRIGger:PULSe:SOURce D9` |  | yes |
| `Set_Trigger_Pulse_Uwidth` | `:TRIGger:PULSe:UWIDth <value>` | numeric | yes |
| `Set_Trigger_Pulse_When` | `:TRIGger:PULSe:WHEN <value>` | enum | yes |
| `Set_Trigger_Pulse_When_NGL` | `:TRIGger:PULSe:WHEN NGL` |  | yes |
| `Set_Trigger_Pulse_When_NGR` | `:TRIGger:PULSe:WHEN NGR` |  | yes |
| `Set_Trigger_Pulse_When_NLES` | `:TRIGger:PULSe:WHEN NLES` |  | yes |
| `Set_Trigger_Pulse_When_PGL` | `:TRIGger:PULSe:WHEN PGL` |  | yes |
| `Set_Trigger_Pulse_When_PGR` | `:TRIGger:PULSe:WHEN PGR` |  | yes |
| `Set_Trigger_Pulse_When_PLES` | `:TRIGger:PULSe:WHEN PLES` |  | yes |
| `Set_Trigger_Pulse_Width` | `:TRIGger:PULSe:WIDTh <value>` | numeric | yes |
| `Set_Trigger_Runt_Alevel` | `:TRIGger:RUNT:ALEVel <value>` | numeric | yes |
| `Set_Trigger_Runt_Blevel` | `:TRIGger:RUNT:BLEVel <value>` | numeric | yes |
| `Set_Trigger_Runt_Polarity` | `:TRIGger:RUNT:POLarity <value>` | enum | yes |
| `Set_Trigger_Runt_Polarity_NEG` | `:TRIGger:RUNT:POLarity NEG` |  | yes |
| `Set_Trigger_Runt_Polarity_POS` | `:TRIGger:RUNT:POLarity POS` |  | yes |
| `Set_Trigger_Runt_Source` | `:TRIGger:RUNT:SOURce <value>` | enum | yes |
| `Set_Trigger_Runt_Source_CHAN1` | `:TRIGger:RUNT:SOURce CHAN1` |  | yes |
| `Set_Trigger_Runt_Source_CHAN2` | `:TRIGger:RUNT:SOURce CHAN2` |  | yes |
| `Set_Trigger_Runt_Source_CHAN3` | `:TRIGger:RUNT:SOURce CHAN3` |  | yes |
| `Set_Trigger_Runt_Source_CHAN4` | `:TRIGger:RUNT:SOURce CHAN4` |  | yes |
| `Set_Trigger_Runt_When` | `:TRIGger:RUNT:WHEN <value>` | enum | yes |
| `Set_Trigger_Runt_When_GLES` | `:TRIGger:RUNT:WHEN GLES` |  | yes |
| `Set_Trigger_Runt_When_GRE` | `:TRIGger:RUNT:WHEN GRE` |  | yes |
| `Set_Trigger_Runt_When_LESS` | `:TRIGger:RUNT:WHEN LESS` |  | yes |
| `Set_Trigger_Runt_When_NONE` | `:TRIGger:RUNT:WHEN NONE` |  | yes |
| `Set_Trigger_Runt_Wlower` | `:TRIGger:RUNT:WLOWer <value>` | numeric | yes |
| `Set_Trigger_Runt_Wupper` | `:TRIGger:RUNT:WUPPer <value>` | numeric | yes |
| `Set_Trigger_Shold_Csrc` | `:TRIGger:SHOLd:CSrc <value>` | enum | yes |
| `Set_Trigger_Shold_Csrc_CHAN1` | `:TRIGger:SHOLd:CSrc CHAN1` |  | yes |
| `Set_Trigger_Shold_Csrc_CHAN2` | `:TRIGger:SHOLd:CSrc CHAN2` |  | yes |
| `Set_Trigger_Shold_Csrc_CHAN3` | `:TRIGger:SHOLd:CSrc CHAN3` |  | yes |
| `Set_Trigger_Shold_Csrc_CHAN4` | `:TRIGger:SHOLd:CSrc CHAN4` |  | yes |
| `Set_Trigger_Shold_Dsrc` | `:TRIGger:SHOLd:DSrc <value>` | enum | yes |
| `Set_Trigger_Shold_Dsrc_CHAN1` | `:TRIGger:SHOLd:DSrc CHAN1` |  | yes |
| `Set_Trigger_Shold_Dsrc_CHAN2` | `:TRIGger:SHOLd:DSrc CHAN2` |  | yes |
| `Set_Trigger_Shold_Dsrc_CHAN3` | `:TRIGger:SHOLd:DSrc CHAN3` |  | yes |
| `Set_Trigger_Shold_Dsrc_CHAN4` | `:TRIGger:SHOLd:DSrc CHAN4` |  | yes |
| `Set_Trigger_Shold_Htime` | `:TRIGger:SHOLd:HTIMe <value>` | numeric | yes |
| `Set_Trigger_Shold_Pattern` | `:TRIGger:SHOLd:PATTern <value>` | unknown | yes |
| `Set_Trigger_Shold_Slope` | `:TRIGger:SHOLd:SLOPe <value>` | enum | yes |
| `Set_Trigger_Shold_Slope_NEG` | `:TRIGger:SHOLd:SLOPe NEG` |  | yes |
| `Set_Trigger_Shold_Slope_POS` | `:TRIGger:SHOLd:SLOPe POS` |  | yes |
| `Set_Trigger_Shold_Stime` | `:TRIGger:SHOLd:STIMe <value>` | numeric | yes |
| `Set_Trigger_Shold_Type` | `:TRIGger:SHOLd:TYPe <value>` | enum | yes |
| `Set_Trigger_Shold_Type_HOL` | `:TRIGger:SHOLd:TYPe HOL` |  | yes |
| `Set_Trigger_Shold_Type_SET` | `:TRIGger:SHOLd:TYPe SET` |  | yes |
| `Set_Trigger_Shold_Type_SETHOL` | `:TRIGger:SHOLd:TYPe SETHOL` |  | yes |
| `Set_Trigger_Slope_Alevel` | `:TRIGger:SLOPe:ALEVel <value>` | numeric | yes |
| `Set_Trigger_Slope_Blevel` | `:TRIGger:SLOPe:BLEVel <value>` | numeric | yes |
| `Set_Trigger_Slope_Source` | `:TRIGger:SLOPe:SOURce <value>` | enum | yes |
| `Set_Trigger_Slope_Source_CHAN1` | `:TRIGger:SLOPe:SOURce CHAN1` |  | yes |
| `Set_Trigger_Slope_Source_CHAN2` | `:TRIGger:SLOPe:SOURce CHAN2` |  | yes |
| `Set_Trigger_Slope_Source_CHAN3` | `:TRIGger:SLOPe:SOURce CHAN3` |  | yes |
| `Set_Trigger_Slope_Source_CHAN4` | `:TRIGger:SLOPe:SOURce CHAN4` |  | yes |
| `Set_Trigger_Slope_Time` | `:TRIGger:SLOPe:TIME <value>` | numeric | yes |
| `Set_Trigger_Slope_Tlower` | `:TRIGger:SLOPe:TLOWer <value>` | numeric | yes |
| `Set_Trigger_Slope_Tupper` | `:TRIGger:SLOPe:TUPPer <value>` | numeric | yes |
| `Set_Trigger_Slope_When` | `:TRIGger:SLOPe:WHEN <value>` | enum | yes |
| `Set_Trigger_Slope_When_NGL` | `:TRIGger:SLOPe:WHEN NGL` |  | yes |
| `Set_Trigger_Slope_When_NGR` | `:TRIGger:SLOPe:WHEN NGR` |  | yes |
| `Set_Trigger_Slope_When_NLES` | `:TRIGger:SLOPe:WHEN NLES` |  | yes |
| `Set_Trigger_Slope_When_PGL` | `:TRIGger:SLOPe:WHEN PGL` |  | yes |
| `Set_Trigger_Slope_When_PGR` | `:TRIGger:SLOPe:WHEN PGR` |  | yes |
| `Set_Trigger_Slope_When_PLES` | `:TRIGger:SLOPe:WHEN PLES` |  | yes |
| `Set_Trigger_Slope_Windows` | `:TRIGger:SLOPe:WINDow <value>` | enum | yes |
| `Set_Trigger_Slope_Windows_TA` | `:TRIGger:SLOPe:WINDow TA` |  | yes |
| `Set_Trigger_Slope_Windows_TAB` | `:TRIGger:SLOPe:WINDow TAB` |  | yes |
| `Set_Trigger_Slope_Windows_TB` | `:TRIGger:SLOPe:WINDow TB` |  | yes |
| `Set_Trigger_Spi_Clevel` | `:TRIGger:SPI:CLEVel <value>` | numeric | yes |
| `Set_Trigger_Spi_Csrc` | `:TRIGger:SPI:CS <value>` | enum | yes |
| `Set_Trigger_Spi_Csrc_CHAN1` | `:TRIGger:SPI:CS CHAN1` |  | yes |
| `Set_Trigger_Spi_Csrc_CHAN2` | `:TRIGger:SPI:CS CHAN2` |  | yes |
| `Set_Trigger_Spi_Csrc_CHAN3` | `:TRIGger:SPI:CS CHAN3` |  | yes |
| `Set_Trigger_Spi_Csrc_CHAN4` | `:TRIGger:SPI:CS CHAN4` |  | yes |
| `Set_Trigger_Spi_Csrc_D0` | `:TRIGger:SPI:CS D0` |  | yes |
| `Set_Trigger_Spi_Csrc_D1` | `:TRIGger:SPI:CS D1` |  | yes |
| `Set_Trigger_Spi_Csrc_D10` | `:TRIGger:SPI:CS D10` |  | yes |
| `Set_Trigger_Spi_Csrc_D11` | `:TRIGger:SPI:CS D11` |  | yes |
| `Set_Trigger_Spi_Csrc_D12` | `:TRIGger:SPI:CS D12` |  | yes |
| `Set_Trigger_Spi_Csrc_D13` | `:TRIGger:SPI:CS D13` |  | yes |
| `Set_Trigger_Spi_Csrc_D14` | `:TRIGger:SPI:CS D14` |  | yes |
| `Set_Trigger_Spi_Csrc_D15` | `:TRIGger:SPI:CS D15` |  | yes |
| `Set_Trigger_Spi_Csrc_D2` | `:TRIGger:SPI:CS D2` |  | yes |
| `Set_Trigger_Spi_Csrc_D3` | `:TRIGger:SPI:CS D3` |  | yes |
| `Set_Trigger_Spi_Csrc_D4` | `:TRIGger:SPI:CS D4` |  | yes |
| `Set_Trigger_Spi_Csrc_D5` | `:TRIGger:SPI:CS D5` |  | yes |
| `Set_Trigger_Spi_Csrc_D6` | `:TRIGger:SPI:CS D6` |  | yes |
| `Set_Trigger_Spi_Csrc_D7` | `:TRIGger:SPI:CS D7` |  | yes |
| `Set_Trigger_Spi_Csrc_D8` | `:TRIGger:SPI:CS D8` |  | yes |
| `Set_Trigger_Spi_Csrc_D9` | `:TRIGger:SPI:CS D9` |  | yes |
| `Set_Trigger_Spi_Data` | `:TRIGger:SPI:DATA <value>` | integer | yes |
| `Set_Trigger_Spi_Dlevel` | `:TRIGger:SPI:DLEVel <value>` | numeric | yes |
| `Set_Trigger_Spi_Mode` | `:TRIGger:SPI:MODE <value>` | enum | yes |
| `Set_Trigger_Spi_Mode_HIGH` | `:TRIGger:SPI:MODE HIGH` |  | yes |
| `Set_Trigger_Spi_Mode_LOW` | `:TRIGger:SPI:MODE LOW` |  | yes |
| `Set_Trigger_Spi_Scl` | `:TRIGger:SPI:SCL <value>` | enum | yes |
| `Set_Trigger_Spi_Scl_CHAN1` | `:TRIGger:SPI:SCL CHAN1` |  | yes |
| `Set_Trigger_Spi_Scl_CHAN2` | `:TRIGger:SPI:SCL CHAN2` |  | yes |
| `Set_Trigger_Spi_Scl_CHAN3` | `:TRIGger:SPI:SCL CHAN3` |  | yes |
| `Set_Trigger_Spi_Scl_CHAN4` | `:TRIGger:SPI:SCL CHAN4` |  | yes |
| `Set_Trigger_Spi_Scl_D0` | `:TRIGger:SPI:SCL D0` |  | yes |
| `Set_Trigger_Spi_Scl_D1` | `:TRIGger:SPI:SCL D1` |  | yes |
| `Set_Trigger_Spi_Scl_D10` | `:TRIGger:SPI:SCL D10` |  | yes |
| `Set_Trigger_Spi_Scl_D11` | `:TRIGger:SPI:SCL D11` |  | yes |
| `Set_Trigger_Spi_Scl_D12` | `:TRIGger:SPI:SCL D12` |  | yes |
| `Set_Trigger_Spi_Scl_D13` | `:TRIGger:SPI:SCL D13` |  | yes |
| `Set_Trigger_Spi_Scl_D14` | `:TRIGger:SPI:SCL D14` |  | yes |
| `Set_Trigger_Spi_Scl_D15` | `:TRIGger:SPI:SCL D15` |  | yes |
| `Set_Trigger_Spi_Scl_D2` | `:TRIGger:SPI:SCL D2` |  | yes |
| `Set_Trigger_Spi_Scl_D3` | `:TRIGger:SPI:SCL D3` |  | yes |
| `Set_Trigger_Spi_Scl_D4` | `:TRIGger:SPI:SCL D4` |  | yes |
| `Set_Trigger_Spi_Scl_D5` | `:TRIGger:SPI:SCL D5` |  | yes |
| `Set_Trigger_Spi_Scl_D6` | `:TRIGger:SPI:SCL D6` |  | yes |
| `Set_Trigger_Spi_Scl_D7` | `:TRIGger:SPI:SCL D7` |  | yes |
| `Set_Trigger_Spi_Scl_D8` | `:TRIGger:SPI:SCL D8` |  | yes |
| `Set_Trigger_Spi_Scl_D9` | `:TRIGger:SPI:SCL D9` |  | yes |
| `Set_Trigger_Spi_Sda` | `:TRIGger:SPI:SDA <value>` | enum | yes |
| `Set_Trigger_Spi_Sda_CHAN1` | `:TRIGger:SPI:SDA CHAN1` |  | yes |
| `Set_Trigger_Spi_Sda_CHAN2` | `:TRIGger:SPI:SDA CHAN2` |  | yes |
| `Set_Trigger_Spi_Sda_CHAN3` | `:TRIGger:SPI:SDA CHAN3` |  | yes |
| `Set_Trigger_Spi_Sda_CHAN4` | `:TRIGger:SPI:SDA CHAN4` |  | yes |
| `Set_Trigger_Spi_Sda_D0` | `:TRIGger:SPI:SDA D0` |  | yes |
| `Set_Trigger_Spi_Sda_D1` | `:TRIGger:SPI:SDA D1` |  | yes |
| `Set_Trigger_Spi_Sda_D10` | `:TRIGger:SPI:SDA D10` |  | yes |
| `Set_Trigger_Spi_Sda_D11` | `:TRIGger:SPI:SDA D11` |  | yes |
| `Set_Trigger_Spi_Sda_D12` | `:TRIGger:SPI:SDA D12` |  | yes |
| `Set_Trigger_Spi_Sda_D13` | `:TRIGger:SPI:SDA D13` |  | yes |
| `Set_Trigger_Spi_Sda_D14` | `:TRIGger:SPI:SDA D14` |  | yes |
| `Set_Trigger_Spi_Sda_D15` | `:TRIGger:SPI:SDA D15` |  | yes |
| `Set_Trigger_Spi_Sda_D2` | `:TRIGger:SPI:SDA D2` |  | yes |
| `Set_Trigger_Spi_Sda_D3` | `:TRIGger:SPI:SDA D3` |  | yes |
| `Set_Trigger_Spi_Sda_D4` | `:TRIGger:SPI:SDA D4` |  | yes |
| `Set_Trigger_Spi_Sda_D5` | `:TRIGger:SPI:SDA D5` |  | yes |
| `Set_Trigger_Spi_Sda_D6` | `:TRIGger:SPI:SDA D6` |  | yes |
| `Set_Trigger_Spi_Sda_D7` | `:TRIGger:SPI:SDA D7` |  | yes |
| `Set_Trigger_Spi_Sda_D8` | `:TRIGger:SPI:SDA D8` |  | yes |
| `Set_Trigger_Spi_Sda_D9` | `:TRIGger:SPI:SDA D9` |  | yes |
| `Set_Trigger_Spi_Slevel` | `:TRIGger:SPI:SLEVel <value>` | numeric | yes |
| `Set_Trigger_Spi_Slope` | `:TRIGger:SPI:SLOPe <value>` | enum | yes |
| `Set_Trigger_Spi_Slope_NEG` | `:TRIGger:SPI:SLOPe NEG` |  | yes |
| `Set_Trigger_Spi_Slope_POS` | `:TRIGger:SPI:SLOPe POS` |  | yes |
| `Set_Trigger_Spi_Timebase` | `:TRIGger:SPI:TIMeout <value>` | numeric | yes |
| `Set_Trigger_Spi_When` | `:TRIGger:SPI:WHEN <value>` | enum | yes |
| `Set_Trigger_Spi_When_CS` | `:TRIGger:SPI:WHEN CS` |  | yes |
| `Set_Trigger_Spi_When_TIM` | `:TRIGger:SPI:WHEN TIM` |  | yes |
| `Set_Trigger_Spi_Width` | `:TRIGger:SPI:WIDTh <value>` | integer | yes |
| `Set_Sweep` | `:TRIGger:SWEep <sweep>` | enum |  |
| `Trigger_Sweep` | `:TRIGger:SWEep <sweep>` | enum |  |
| `Set_Sweep_AUTO` | `:TRIGger:SWEep AUTO` |  | yes |
| `Trigger_Sweep_AUTO` | `:TRIGger:SWEep AUTO` |  | yes |
| `Set_Sweep_NORM` | `:TRIGger:SWEep NORM` |  | yes |
| `Trigger_Sweep_NORM` | `:TRIGger:SWEep NORM` |  | yes |
| `Set_Sweep_SING` | `:TRIGger:SWEep SING` |  | yes |
| `Trigger_Sweep_SING` | `:TRIGger:SWEep SING` |  | yes |
| `Set_Trigger_Timebase_Slope` | `:TRIGger:TIMeout:SLOPe <value>` | enum | yes |
| `Set_Trigger_Timebase_Slope_NEG` | `:TRIGger:TIMeout:SLOPe NEG` |  | yes |
| `Set_Trigger_Timebase_Slope_POS` | `:TRIGger:TIMeout:SLOPe POS` |  | yes |
| `Set_Trigger_Timebase_Slope_RFAL` | `:TRIGger:TIMeout:SLOPe RFAL` |  | yes |
| `Set_Trigger_Timebase_Source` | `:TRIGger:TIMeout:SOURce <value>` | enum | yes |
| `Set_Trigger_Timebase_Source_CHAN1` | `:TRIGger:TIMeout:SOURce CHAN1` |  | yes |
| `Set_Trigger_Timebase_Source_CHAN2` | `:TRIGger:TIMeout:SOURce CHAN2` |  | yes |
| `Set_Trigger_Timebase_Source_CHAN3` | `:TRIGger:TIMeout:SOURce CHAN3` |  | yes |
| `Set_Trigger_Timebase_Source_CHAN4` | `:TRIGger:TIMeout:SOURce CHAN4` |  | yes |
| `Set_Trigger_Timebase_Source_D0` | `:TRIGger:TIMeout:SOURce D0` |  | yes |
| `Set_Trigger_Timebase_Source_D1` | `:TRIGger:TIMeout:SOURce D1` |  | yes |
| `Set_Trigger_Timebase_Source_D10` | `:TRIGger:TIMeout:SOURce D10` |  | yes |
| `Set_Trigger_Timebase_Source_D11` | `:TRIGger:TIMeout:SOURce D11` |  | yes |
| `Set_Trigger_Timebase_Source_D12` | `:TRIGger:TIMeout:SOURce D12` |  | yes |
| `Set_Trigger_Timebase_Source_D13` | `:TRIGger:TIMeout:SOURce D13` |  | yes |
| `Set_Trigger_Timebase_Source_D14` | `:TRIGger:TIMeout:SOURce D14` |  | yes |
| `Set_Trigger_Timebase_Source_D15` | `:TRIGger:TIMeout:SOURce D15` |  | yes |
| `Set_Trigger_Timebase_Source_D2` | `:TRIGger:TIMeout:SOURce D2` |  | yes |
| `Set_Trigger_Timebase_Source_D3` | `:TRIGger:TIMeout:SOURce D3` |  | yes |
| `Set_Trigger_Timebase_Source_D4` | `:TRIGger:TIMeout:SOURce D4` |  | yes |
| `Set_Trigger_Timebase_Source_D5` | `:TRIGger:TIMeout:SOURce D5` |  | yes |
| `Set_Trigger_Timebase_Source_D6` | `:TRIGger:TIMeout:SOURce D6` |  | yes |
| `Set_Trigger_Timebase_Source_D7` | `:TRIGger:TIMeout:SOURce D7` |  | yes |
| `Set_Trigger_Timebase_Source_D8` | `:TRIGger:TIMeout:SOURce D8` |  | yes |
| `Set_Trigger_Timebase_Source_D9` | `:TRIGger:TIMeout:SOURce D9` |  | yes |
| `Set_Trigger_Timebase_Timebase` | `:TRIGger:TIMeout:TIMe <value>` | numeric | yes |
| `Set_Trigger_Video_Level` | `:TRIGger:VIDeo:LEVel <value>` | numeric | yes |
| `Set_Trigger_Video_Line` | `:TRIGger:VIDeo:LINE <value>` | integer | yes |
| `Set_Trigger_Video_Mode` | `:TRIGger:VIDeo:MODE <value>` | enum | yes |
| `Set_Trigger_Video_Mode_ALIN` | `:TRIGger:VIDeo:MODE ALIN` |  | yes |
| `Set_Trigger_Video_Mode_EVEN` | `:TRIGger:VIDeo:MODE EVEN` |  | yes |
| `Set_Trigger_Video_Mode_LINE` | `:TRIGger:VIDeo:MODE LINE` |  | yes |
| `Set_Trigger_Video_Mode_ODDF` | `:TRIGger:VIDeo:MODE ODDF` |  | yes |
| `Set_Trigger_Video_Polarity` | `:TRIGger:VIDeo:POLarity <value>` | enum | yes |
| `Set_Trigger_Video_Polarity_NEG` | `:TRIGger:VIDeo:POLarity NEG` |  | yes |
| `Set_Trigger_Video_Polarity_POS` | `:TRIGger:VIDeo:POLarity POS` |  | yes |
| `Set_Trigger_Video_Source` | `:TRIGger:VIDeo:SOURce <value>` | enum | yes |
| `Set_Trigger_Video_Source_CHAN1` | `:TRIGger:VIDeo:SOURce CHAN1` |  | yes |
| `Set_Trigger_Video_Source_CHAN2` | `:TRIGger:VIDeo:SOURce CHAN2` |  | yes |
| `Set_Trigger_Video_Source_CHAN3` | `:TRIGger:VIDeo:SOURce CHAN3` |  | yes |
| `Set_Trigger_Video_Source_CHAN4` | `:TRIGger:VIDeo:SOURce CHAN4` |  | yes |
| `Set_Trigger_Video_Standard_480P` | `:TRIGger:VIDeo:STANdard 480P` |  | yes |
| `Set_Trigger_Video_Standard_576P` | `:TRIGger:VIDeo:STANdard 576P` |  | yes |
| `Set_Trigger_Video_Standard` | `:TRIGger:VIDeo:STANdard <value>` | enum | yes |
| `Set_Trigger_Video_Standard_NTSC` | `:TRIGger:VIDeo:STANdard NTSC` |  | yes |
| `Set_Trigger_Video_Standard_PALS` | `:TRIGger:VIDeo:STANdard PALS` |  | yes |
| `Set_Trigger_Windows_Alevel` | `:TRIGger:WINDows:ALEVel <value>` | numeric | yes |
| `Set_Trigger_Windows_Blevel` | `:TRIGger:WINDows:BLEVel <value>` | numeric | yes |
| `Set_Trigger_Windows_Positive` | `:TRIGger:WINDows:POSition <value>` | enum | yes |
| `Set_Trigger_Windows_Positive_ENTER` | `:TRIGger:WINDows:POSition ENTER` |  | yes |
| `Set_Trigger_Windows_Positive_EXIT` | `:TRIGger:WINDows:POSition EXIT` |  | yes |
| `Set_Trigger_Windows_Positive_TIM` | `:TRIGger:WINDows:POSition TIM` |  | yes |
| `Set_Trigger_Windows_Slope` | `:TRIGger:WINDows:SLOPe <value>` | enum | yes |
| `Set_Trigger_Windows_Slope_NEG` | `:TRIGger:WINDows:SLOPe NEG` |  | yes |
| `Set_Trigger_Windows_Slope_POS` | `:TRIGger:WINDows:SLOPe POS` |  | yes |
| `Set_Trigger_Windows_Slope_RFAL` | `:TRIGger:WINDows:SLOPe RFAL` |  | yes |
| `Set_Trigger_Windows_Source` | `:TRIGger:WINDows:SOURce <value>` | enum | yes |
| `Set_Trigger_Windows_Source_CHAN1` | `:TRIGger:WINDows:SOURce CHAN1` |  | yes |
| `Set_Trigger_Windows_Source_CHAN2` | `:TRIGger:WINDows:SOURce CHAN2` |  | yes |
| `Set_Trigger_Windows_Source_CHAN3` | `:TRIGger:WINDows:SOURce CHAN3` |  | yes |
| `Set_Trigger_Windows_Source_CHAN4` | `:TRIGger:WINDows:SOURce CHAN4` |  | yes |
| `Set_Trigger_Windows_Timebase` | `:TRIGger:WINDows:TIMe <value>` | numeric | yes |
| `Set_Voltage_Level_Immediate_Amplitude` | `:VOLTage:LEVel:IMMediate:AMPLitude <value>` | numeric | yes |
| `Set_Immediate_Offset` | `:VOLTage:LEVel:IMMediate:OFFSet <value>` | numeric | yes |
| `Set_Voltage_Offset` | `:VOLTage:OFFSet <value>` | numeric | yes |
| `Set_Waveform_Format` | `:WAVeform:FORMat <format>` | enum |  |
| `Set_Waveform_Format_ASC` | `:WAVeform:FORMat ASC` |  | yes |
| `Set_Waveform_Format_BYTE` | `:WAVeform:FORMat BYTE` |  | yes |
| `Set_Waveform_Format_WORD` | `:WAVeform:FORMat WORD` |  | yes |
| `Set_Waveform_Mode` | `:WAVeform:MODE <mode>` | enum |  |
| `Set_Waveform_Mode_MAX` | `:WAVeform:MODE MAX` |  | yes |
| `Set_Waveform_Mode_NORM` | `:WAVeform:MODE NORM` |  | yes |
| `Set_Waveform_Mode_RAW` | `:WAVeform:MODE RAW` |  | yes |
| `Set_Waveform_Source` | `:WAVeform:SOURce <source>` | enum |  |
| `Set_Waveform_Source_CHAN1` | `:WAVeform:SOURce CHAN1` |  | yes |
| `Set_Waveform_Source_CHAN2` | `:WAVeform:SOURce CHAN2` |  | yes |
| `Set_Waveform_Source_CHAN3` | `:WAVeform:SOURce CHAN3` |  | yes |
| `Set_Waveform_Source_CHAN4` | `:WAVeform:SOURce CHAN4` |  | yes |
| `Set_Waveform_Source_D0` | `:WAVeform:SOURce D0` |  | yes |
| `Set_Waveform_Source_D1` | `:WAVeform:SOURce D1` |  | yes |
| `Set_Waveform_Source_D10` | `:WAVeform:SOURce D10` |  | yes |
| `Set_Waveform_Source_D11` | `:WAVeform:SOURce D11` |  | yes |
| `Set_Waveform_Source_D12` | `:WAVeform:SOURce D12` |  | yes |
| `Set_Waveform_Source_D13` | `:WAVeform:SOURce D13` |  | yes |
| `Set_Waveform_Source_D14` | `:WAVeform:SOURce D14` |  | yes |
| `Set_Waveform_Source_D15` | `:WAVeform:SOURce D15` |  | yes |
| `Set_Waveform_Source_D2` | `:WAVeform:SOURce D2` |  | yes |
| `Set_Waveform_Source_D3` | `:WAVeform:SOURce D3` |  | yes |
| `Set_Waveform_Source_D4` | `:WAVeform:SOURce D4` |  | yes |
| `Set_Waveform_Source_D5` | `:WAVeform:SOURce D5` |  | yes |
| `Set_Waveform_Source_D6` | `:WAVeform:SOURce D6` |  | yes |
| `Set_Waveform_Source_D7` | `:WAVeform:SOURce D7` |  | yes |
| `Set_Waveform_Source_D8` | `:WAVeform:SOURce D8` |  | yes |
| `Set_Waveform_Source_D9` | `:WAVeform:SOURce D9` |  | yes |
| `Set_Waveform_Source_MATH` | `:WAVeform:SOURce MATH` |  | yes |
| `Set_Waveform_Start` | `:WAVeform:STARt <value>` | integer | yes |
| `Set_Waveform_Stop` | `:WAVeform:STOP <value>` | integer | yes |

### do (63)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Do_Cls` | `*CLS` |  | yes |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  | yes |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Apply_Noise` | `:APPLy:NOISe` |  | yes |
| `Do_Apply_Pulse` | `:APPLy:PULSe` |  | yes |
| `Do_Apply_Ramp` | `:APPLy:RAMP` |  | yes |
| `Do_Apply_Sinusoid` | `:APPLy:SINusoid` |  | yes |
| `Do_Apply_Square` | `:APPLy:SQUare` |  | yes |
| `Do_Apply_User` | `:APPLy:USER` |  | yes |
| `Auto` | `:AUToscale` |  |  |
| `Auto_Scale` | `:AUToscale` |  |  |
| `Do_Calibrate_Quit` | `:CALibrate:QUIT` |  | yes |
| `Do_Calibrate_Start` | `:CALibrate:STARt` |  | yes |
| `CH1_OFF` | `:CHANnel1:DISPlay OFF` |  |  |
| `CH1_ON` | `:CHANnel1:DISPlay ON` |  |  |
| `CH2_OFF` | `:CHANnel2:DISPlay OFF` |  |  |
| `CH2_ON` | `:CHANnel2:DISPlay ON` |  |  |
| `CH3_OFF` | `:CHANnel3:DISPlay OFF` |  |  |
| `CH3_ON` | `:CHANnel3:DISPlay ON` |  |  |
| `CH4_OFF` | `:CHANnel4:DISPlay OFF` |  |  |
| `CH4_ON` | `:CHANnel4:DISPlay ON` |  |  |
| `Clear` | `:CLEar` |  |  |
| `Do_Cursor_Manual` | `:CURSor:MANual` |  | yes |
| `Do_Cursor_Track` | `:CURSor:TRACk` |  | yes |
| `Do_Cursor_Xy` | `:CURSor:XY` |  | yes |
| `Do_Data_Dac` | `:DATA:DAC<chan>` |  | yes |
| `Do_Display_Clear` | `:DISPlay:CLEar` |  | yes |
| `Do_La_Autoscale` | `:LA:AUTosort` |  | yes |
| `Do_La_Digital` | `:LA:DIGital` |  | yes |
| `Do_La_Pod` | `:LA:POD` |  | yes |
| `Do_Mask_Create` | `:MASK:CREate` |  | yes |
| `Do_Mask_Reset` | `:MASK:RESet` |  | yes |
| `Do_Math_Filter` | `:MATH:FILTer` |  | yes |
| `Do_Math_Reset` | `:MATH:RESet` |  | yes |
| `Execute Command` | `:MEASure:CLEar` |  |  |
| `Do_Measure_Recover` | `:MEASure:RECover` |  | yes |
| `Do_Measure_Statistic_Reset` | `:MEASure:STATistic:RESet` |  | yes |
| `Do_Phase_Initiate` | `:PHASe:INITiate` |  | yes |
| `Run` | `:RUN` |  |  |
| `Single` | `:SINGle` |  |  |
| `Stop` | `:STOP` |  |  |
| `Do_System_Option_Install` | `:SYSTem:OPTion:INSTall` |  | yes |
| `Do_System_Option_Uninstall` | `:SYSTem:OPTion:UNINSTall` |  | yes |
| `Force_Trigger` | `:TFORce` |  |  |
| `Do_Trigger_Delay` | `:TRIGger:DELay` |  | yes |
| `Do_Trigger_Duration` | `:TRIGger:DURATion` |  | yes |
| `Do_Trigger_Edge` | `:TRIGger:EDGe` |  | yes |
| `Do_Trigger_Iic` | `:TRIGger:IIC` |  | yes |
| `Do_Trigger_Nedge` | `:TRIGger:NEDGe` |  | yes |
| `Do_Trigger_Pattern` | `:TRIGger:PATTern` |  | yes |
| `Do_Trigger_Pulse` | `:TRIGger:PULSe` |  | yes |
| `Do_Trigger_Rs` | `:TRIGger:RS<chan>` |  | yes |
| `Do_Trigger_Runt` | `:TRIGger:RUNT` |  | yes |
| `Do_Trigger_Shold` | `:TRIGger:SHOLd` |  | yes |
| `Do_Trigger_Slope` | `:TRIGger:SLOPe` |  | yes |
| `Do_Trigger_Spi` | `:TRIGger:SPI` |  | yes |
| `Do_Trigger_Timebase` | `:TRIGger:TIMeout` |  | yes |
| `Do_Trigger_Video` | `:TRIGger:VIDeo` |  | yes |
| `Do_Trigger_Windows` | `:TRIGger:WINDows` |  | yes |
| `Do_Voltage_Level` | `:VOLTage:LEVel` |  | yes |
| `Do_Voltage_Level_Immediate_Offset` | `:VOLTage:LEVel:IMMediate:OFFSet` |  | yes |
| `Do_Waveform_Sor` | `:WAV:SOR` |  | yes |

### nab (373)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Acquire_Averages` | `:ACQuire:AVERages?` |  | yes |
| `Get_Acquire_Mdepth` | `:ACQuire:MDEPth?` |  | yes |
| `Get_Acquire_Srate` | `:ACQuire:SRATe?` |  | yes |
| `Get_Channel_Display` | `:CHAN1:DISP?` |  | yes |
| `Get_Channel_Bwlimit` | `:CHANnel1:BWLimit?` |  | yes |
| `Get_Channel_Coupling` | `:CHANnel1:COUPling?` |  | yes |
| `channel_settings_1` | `:CHANnel1:DISPlay?;:CHANnel1:SCALe?;:CHANnel1:OFFSet?` |  | yes |
| `Get_Channel_Invert` | `:CHANnel1:INVert?` |  | yes |
| `Get_Channel_Offset` | `:CHANnel1:OFFSet?` |  | yes |
| `Get_Channel_Probe` | `:CHANnel1:PROBe?` |  | yes |
| `Get_Channel_Range` | `:CHANnel1:RANGe?` |  | yes |
| `Get_Channel_Scale` | `:CHANnel1:SCALe?` |  | yes |
| `Get_Channel_Tcalibrate` | `:CHANnel1:TCAL?` |  | yes |
| `Get_Channel_Units` | `:CHANnel1:UNITs?` |  | yes |
| `Get_Channel_Vernier` | `:CHANnel1:VERNier?` |  | yes |
| `channel_settings_2` | `:CHANnel2:DISPlay?;:CHANnel2:SCALe?;:CHANnel2:OFFSet?` |  | yes |
| `channel_settings_3` | `:CHANnel3:DISPlay?;:CHANnel3:SCALe?;:CHANnel3:OFFSet?` |  | yes |
| `channel_settings_4` | `:CHANnel4:DISPlay?;:CHANnel4:SCALe?;:CHANnel4:OFFSet?` |  | yes |
| `Get_Cursor_Manual_Ax` | `:CURSor:MANual:AX?` |  | yes |
| `Get_Cursor_Manual_Ay` | `:CURSor:MANual:AY?` |  | yes |
| `Get_Cursor_Manual_Bx` | `:CURSor:MANual:BX?` |  | yes |
| `Get_Cursor_Manual_By` | `:CURSor:MANual:BY?` |  | yes |
| `Get_Cursor_Manual_Ixdelta` | `:CURSor:MANual:IXDELta?` |  | yes |
| `Get_Cursor_Manual_Source` | `:CURSor:MANual:SOURce?` |  | yes |
| `Get_Cursor_Manual_Tunit` | `:CURSor:MANual:TUNit?` |  | yes |
| `Get_Cursor_Manual_Vunit` | `:CURSor:MANual:VUNit?` |  | yes |
| `Get_Cursor_Manual_Xdelta` | `:CURSor:MANual:XDELta?` |  | yes |
| `Get_Cursor_Manual_Ydelta` | `:CURSor:MANual:YDELta?` |  | yes |
| `Get_Cursor_Mode` | `:CURSor:MODE?` |  | yes |
| `Get_Cursor_Track_Ax` | `:CURSor:TRACk:AX?` |  | yes |
| `Get_Cursor_Track_Ay` | `:CURSor:TRACk:AY?` |  | yes |
| `Get_Cursor_Track_Bx` | `:CURSor:TRACk:BX?` |  | yes |
| `Get_Cursor_Track_By` | `:CURSor:TRACk:BY?` |  | yes |
| `Get_Cursor_Track_Ixdelta` | `:CURSor:TRACk:IXDELTA?` |  | yes |
| `Get_Cursor_Track_Source` | `:CURSor:TRACk:SOURce<chan>?` |  | yes |
| `Get_Cursor_Track_Xdelta` | `:CURSor:TRACk:XDELta?` |  | yes |
| `Get_Cursor_Track_Ydelta` | `:CURSor:TRACk:YDELta?` |  | yes |
| `Get_Cursor_Xy_Ax` | `:CURSor:XY:AX?` |  | yes |
| `Get_Cursor_Xy_Ay` | `:CURSor:XY:AY?` |  | yes |
| `Get_Cursor_Xy_Bx` | `:CURSor:XY:BX?` |  | yes |
| `Get_Cursor_Xy_By` | `:CURSor:XY:BY?` |  | yes |
| `Get_Data_Load` | `:DATA:LOAD?` |  | yes |
| `Get_Data_Points_Internal` | `:DATA:POINts:INTerpolate?` |  | yes |
| `Get_Data_Points` | `:DATA:POINts?` |  | yes |
| `Get_Data_Value` | `:DATA:VALue?` |  | yes |
| `Get_Decoder_Config_Endian` | `:DECoder1:CONFig:ENDian?` |  | yes |
| `Get_Decoder_Config_Format` | `:DECoder1:CONFig:FORMat?` |  | yes |
| `Get_Decoder_Config_Label` | `:DECoder1:CONFig:LABel?` |  | yes |
| `Get_Decoder_Config_Line` | `:DECoder1:CONFig:LINE?` |  | yes |
| `Get_Decoder_Config_Srate` | `:DECoder1:CONFig:SRATe?` |  | yes |
| `Get_Decoder_Config_Width` | `:DECoder1:CONFig:WIDth?` |  | yes |
| `Get_Decoder_Display` | `:DECoder1:DISPlay?` |  | yes |
| `Get_Decoder_Format` | `:DECoder1:FORMat?` |  | yes |
| `Get_Decoder_Iic_Address` | `:DECoder1:IIC:ADDRess?` |  | yes |
| `Get_Decoder_Iic_Clk` | `:DECoder1:IIC:CLK?` |  | yes |
| `Get_Decoder_Iic_Data` | `:DECoder1:IIC:DATA?` |  | yes |
| `Get_Decoder_Mode` | `:DECoder1:MODE?` |  | yes |
| `Get_Decoder_Parallel_Bitx` | `:DECoder1:PARallel:BITX?` |  | yes |
| `Get_Decoder_Parallel_Ccompensation` | `:DECoder1:PARallel:CCOMpensation?` |  | yes |
| `Get_Decoder_Parallel_Clk` | `:DECoder1:PARallel:CLK?` |  | yes |
| `Get_Decoder_Parallel_Edge` | `:DECoder1:PARallel:EDGE?` |  | yes |
| `Get_Decoder_Parallel_Nreject` | `:DECoder1:PARallel:NREJect?` |  | yes |
| `Get_Decoder_Parallel_Nrtime` | `:DECoder1:PARallel:NRTime?` |  | yes |
| `Get_Decoder_Parallel_Plot` | `:DECoder1:PARallel:PLOT?` |  | yes |
| `Get_Decoder_Parallel_Polarity` | `:DECoder1:PARallel:POLarity?` |  | yes |
| `Get_Decoder_Parallel_Source` | `:DECoder1:PARallel:SOURce?` |  | yes |
| `Get_Decoder_Parallel_Width` | `:DECoder1:PARallel:WIDTh?` |  | yes |
| `Get_Decoder_Positive` | `:DECoder1:POSition?` |  | yes |
| `Get_Decoder_Spi_Clk` | `:DECoder1:SPI:CLK?` |  | yes |
| `Get_Decoder_Spi_Csrc` | `:DECoder1:SPI:CS?` |  | yes |
| `Get_Decoder_Spi_Edge` | `:DECoder1:SPI:EDGE?` |  | yes |
| `Get_Decoder_Spi_Endian` | `:DECoder1:SPI:ENDian?` |  | yes |
| `Get_Decoder_Spi_Miso` | `:DECoder1:SPI:MISO?` |  | yes |
| `Get_Decoder_Spi_Mode` | `:DECoder1:SPI:MODE?` |  | yes |
| `Get_Decoder_Spi_Mosi` | `:DECoder1:SPI:MOSI?` |  | yes |
| `Get_Decoder_Spi_Polarity` | `:DECoder1:SPI:POLarity?` |  | yes |
| `Get_Decoder_Spi_Select` | `:DECoder1:SPI:SELect?` |  | yes |
| `Get_Decoder_Spi_Timebase` | `:DECoder1:SPI:TIMeout?` |  | yes |
| `Get_Decoder_Spi_Width` | `:DECoder1:SPI:WIDTh?` |  | yes |
| `Get_Decoder_Threshold_Channel` | `:DECoder1:THREshold:CHANnel<chan>?` |  | yes |
| `Get_Decoder_Uart_Baud` | `:DECoder1:UART:BAUD?` |  | yes |
| `Get_Decoder_Uart_Endian` | `:DECoder1:UART:ENDian?` |  | yes |
| `Get_Decoder_Uart_Parallel` | `:DECoder1:UART:PARity?` |  | yes |
| `Get_Decoder_Uart_Polarity` | `:DECoder1:UART:POLarity?` |  | yes |
| `Get_Decoder_Uart_Rx` | `:DECoder1:UART:RX?` |  | yes |
| `Get_Decoder_Uart_Stop` | `:DECoder1:UART:STOP?` |  | yes |
| `Get_Decoder_Uart_Tx` | `:DECoder1:UART:TX?` |  | yes |
| `Get_Decoder_Uart_Width` | `:DECoder1:UART:WIDTh?` |  | yes |
| `Get_Config_Endian` | `:DECoder<n>:CONFig:ENDian?` |  | yes |
| `Get_Config_Format` | `:DECoder<n>:CONFig:FORMat?` |  | yes |
| `Get_Config_Label` | `:DECoder<n>:CONFig:LABel?` |  | yes |
| `Get_Config_Line` | `:DECoder<n>:CONFig:LINE?` |  | yes |
| `Get_Config_Srate` | `:DECoder<n>:CONFig:SRATe?` |  | yes |
| `Get_Config_Width` | `:DECoder<n>:CONFig:WIDth?` |  | yes |
| `Get_Iic_Address` | `:DECoder<n>:IIC:ADDRess?` |  | yes |
| `Get_Iic_Clk` | `:DECoder<n>:IIC:CLK?` |  | yes |
| `Get_Iic_Data` | `:DECoder<n>:IIC:DATA?` |  | yes |
| `Get_Parallel_Bitx` | `:DECoder<n>:PARallel:BITX?` |  | yes |
| `Get_Parallel_Ccompensation` | `:DECoder<n>:PARallel:CCOMpensation?` |  | yes |
| `Get_Parallel_Clk` | `:DECoder<n>:PARallel:CLK?` |  | yes |
| `Get_Parallel_Edge` | `:DECoder<n>:PARallel:EDGE?` |  | yes |
| `Get_Parallel_Nreject` | `:DECoder<n>:PARallel:NREJect?` |  | yes |
| `Get_Parallel_Nrtime` | `:DECoder<n>:PARallel:NRTime?` |  | yes |
| `Get_Parallel_Plot` | `:DECoder<n>:PARallel:PLOT?` |  | yes |
| `Get_Parallel_Polarity` | `:DECoder<n>:PARallel:POLarity?` |  | yes |
| `Get_Parallel_Source` | `:DECoder<n>:PARallel:SOURce?` |  | yes |
| `Get_Parallel_Width` | `:DECoder<n>:PARallel:WIDTh?` |  | yes |
| `Get_Spi_Clk` | `:DECoder<n>:SPI:CLK?` |  | yes |
| `Get_Spi_Csrc` | `:DECoder<n>:SPI:CS?` |  | yes |
| `Get_Spi_Edge` | `:DECoder<n>:SPI:EDGE?` |  | yes |
| `Get_Spi_Endian` | `:DECoder<n>:SPI:ENDian?` |  | yes |
| `Get_Spi_Miso` | `:DECoder<n>:SPI:MISO?` |  | yes |
| `Get_Spi_Mode` | `:DECoder<n>:SPI:MODE?` |  | yes |
| `Get_Spi_Mosi` | `:DECoder<n>:SPI:MOSI?` |  | yes |
| `Get_Spi_Polarity` | `:DECoder<n>:SPI:POLarity?` |  | yes |
| `Get_Spi_Select` | `:DECoder<n>:SPI:SELect?` |  | yes |
| `Get_Spi_Timebase` | `:DECoder<n>:SPI:TIMeout?` |  | yes |
| `Get_Spi_Width` | `:DECoder<n>:SPI:WIDTh?` |  | yes |
| `Get_Threshold_Channel` | `:DECoder<n>:THREshold:CHANnel<chan>?` |  | yes |
| `Get_Uart_Baud` | `:DECoder<n>:UART:BAUD?` |  | yes |
| `Get_Uart_Endian` | `:DECoder<n>:UART:ENDian?` |  | yes |
| `Get_Uart_Parallel` | `:DECoder<n>:UART:PARity?` |  | yes |
| `Get_Uart_Polarity` | `:DECoder<n>:UART:POLarity?` |  | yes |
| `Get_Uart_Rx` | `:DECoder<n>:UART:RX?` |  | yes |
| `Get_Uart_Stop` | `:DECoder<n>:UART:STOP?` |  | yes |
| `Get_Uart_Tx` | `:DECoder<n>:UART:TX?` |  | yes |
| `Get_Uart_Width` | `:DECoder<n>:UART:WIDTh?` |  | yes |
| `Get_Display_Data` | `:DISPlay:DATA?` |  | yes |
| `Get_Display_Gbrightness` | `:DISPlay:GBRightness?` |  | yes |
| `Get_Display_Grading_Time` | `:DISPlay:GRADing:TIME?` |  | yes |
| `Get_Display_Grid` | `:DISPlay:GRID?` |  | yes |
| `Get_Display_Wbrightness` | `:DISPlay:WBRightness?` |  | yes |
| `Get_Etable_Color` | `:ETABle1:COLumn?` |  | yes |
| `Get_Etable_Data` | `:ETABle1:DATA?` |  | yes |
| `Get_Etable_Display` | `:ETABle1:DISP?` |  | yes |
| `Get_Etable_Format` | `:ETABle1:FORMat?` |  | yes |
| `Get_Etable_Row` | `:ETABle1:ROW?` |  | yes |
| `Get_Etable_Sort` | `:ETABle1:SORT?` |  | yes |
| `Get_Etable_View` | `:ETABle1:VIEW?` |  | yes |
| `Get_Frequency_Fixed` | `:FREQuency:FIXed?` |  | yes |
| `Get_Function_Ramp_Symmetry` | `:FUNCtion:RAMP:SYMMetry?` |  | yes |
| `Get_Function_Shape` | `:FUNCtion:SHAPe?` |  | yes |
| `Get_Function_Wrecord_Enable` | `:FUNCtion:WRECord:ENABle?` |  | yes |
| `Get_Function_Wrecord_Fend` | `:FUNCtion:WRECord:FEND?` |  | yes |
| `Get_Function_Wrecord_Finterval` | `:FUNCtion:WRECord:FINTerval?` |  | yes |
| `Get_Function_Wrecord_Fmax` | `:FUNCtion:WRECord:FMAX?` |  | yes |
| `Get_Function_Wrecord_Operator` | `:FUNCtion:WRECord:OPERate?` |  | yes |
| `Get_Function_Wrecord_Prompt` | `:FUNCtion:WRECord:PROMpt?` |  | yes |
| `Get_Function_Wreplay_Direction` | `:FUNCtion:WREPlay:DIRection?` |  | yes |
| `Get_Function_Wreplay_Fcurrent` | `:FUNCtion:WREPlay:FCURrent?` |  | yes |
| `Get_Function_Wreplay_Fend` | `:FUNCtion:WREPlay:FEND?` |  | yes |
| `Get_Function_Wreplay_Finterval` | `:FUNCtion:WREPlay:FINTerval?` |  | yes |
| `Get_Function_Wreplay_Fmax` | `:FUNCtion:WREPlay:FMAX?` |  | yes |
| `Get_Function_Wreplay_Fstart` | `:FUNCtion:WREPlay:FSTart?` |  | yes |
| `Get_Function_Wreplay_Mode` | `:FUNCtion:WREPlay:MODE?` |  | yes |
| `Get_Function_Wreplay_Operator` | `:FUNCtion:WREPlay:OPERate?` |  | yes |
| `Get_La_Active` | `:LA:ACTive?` |  | yes |
| `Get_La_Digital_Positive` | `:LA:DIGital1:POSition?` |  | yes |
| `Get_La_Digital_Display` | `:LA:DIGital3:DISPlay?` |  | yes |
| `Get_La_Display` | `:LA:DISPlay?` |  | yes |
| `Get_La_Pod_Display` | `:LA:POD1:DISPlay?` |  | yes |
| `Get_La_Pod_Threshold` | `:LA:POD1:THReshold?` |  | yes |
| `Get_La_Size` | `:LA:SIZE?` |  | yes |
| `Get_La_Statistic` | `:LA:STATe?` |  | yes |
| `Get_La_Tcalibrate` | `:LA:TCALibrate?` |  | yes |
| `Get_Mask_Enable` | `:MASK:ENABle?` |  | yes |
| `Get_Mask_Failed` | `:MASK:FAILed?` |  | yes |
| `Get_Mask_Mdisplay` | `:MASK:MDISplay?` |  | yes |
| `Get_Mask_Operator` | `:MASK:OPERate?` |  | yes |
| `Get_Mask_Output` | `:MASK:OUTPut?` |  | yes |
| `Get_Mask_Passed` | `:MASK:PASSed?` |  | yes |
| `Get_Mask_Sooutput` | `:MASK:SOOutput?` |  | yes |
| `Get_Mask_Source` | `:MASK:SOURce?` |  | yes |
| `Get_Mask_Total` | `:MASK:TOTal?` |  | yes |
| `Get_Math_Display` | `:MATH:DISPlay?` |  | yes |
| `math_settings` | `:MATH:DISPlay?;:MATH:OPERator?;:MATH:SCALe?;:MATH:OFFSet?` |  | yes |
| `Get_Math_Fft_Hcenter` | `:MATH:FFT:HCENter?` |  | yes |
| `Get_Math_Fft_Hscale` | `:MATH:FFT:HSCale?` |  | yes |
| `Get_Math_Fft_Mode` | `:MATH:FFT:MODE?` |  | yes |
| `Get_Math_Fft_Source` | `:MATH:FFT:SOURce?` |  | yes |
| `Get_Math_Fft_Split` | `:MATH:FFT:SPLit?` |  | yes |
| `Get_Math_Fft_Units` | `:MATH:FFT:UNIT?` |  | yes |
| `Get_Math_Fft_Windows` | `:MATH:FFT:WINDow?` |  | yes |
| `Get_Math_Invert` | `:MATH:INVert?` |  | yes |
| `Get_Math_Lsou` | `:MATH:LSOUrce<chan>?` |  | yes |
| `Get_Math_Offset` | `:MATH:OFFSet?` |  | yes |
| `Get_Math_Operator` | `:MATH:OPERator?` |  | yes |
| `Get_Math_Option_Ascale` | `:MATH:OPTion:ASCale?` |  | yes |
| `Get_Math_Option_Distance` | `:MATH:OPTion:DIStance?` |  | yes |
| `Get_Math_Option_Endian` | `:MATH:OPTion:END?` |  | yes |
| `Get_Math_Option_Fx_Operator` | `:MATH:OPTion:FX:OPERator?` |  | yes |
| `Get_Math_Option_Fx_Source` | `:MATH:OPTion:FX:SOURce<chan>?` |  | yes |
| `Get_Math_Option_Invert` | `:MATH:OPTion:INVert?` |  | yes |
| `Get_Math_Option_Sensitivity` | `:MATH:OPTion:SENSitivity?` |  | yes |
| `Get_Math_Option_Start` | `:MATH:OPTion:STARt?` |  | yes |
| `Get_Math_Option_Threshold` | `:MATH:OPTion:THReshold<chan>?` |  | yes |
| `Get_Math_Scale` | `:MATH:SCALe?` |  | yes |
| `Get_Math_Source` | `:MATH:SOURce<chan>?` |  | yes |
| `Get_Measure_Adisplay` | `:MEASure:ADISplay?` |  | yes |
| `Get_Measure_Amsource` | `:MEASure:AMSource?` |  | yes |
| `Get_Measure_Counter_Source` | `:MEASure:COUNter:SOURce?` |  | yes |
| `Get_Measure_Counter_Value` | `:MEASure:COUNter:VALue?` |  | yes |
| `Measure_Frequency` | `:MEASure:ITEM? FREQ,<chan>` |  |  |
| `Measure_Vpp` | `:MEASure:ITEM? VPP,<chan>` |  |  |
| `measure_1` | `:MEASure:ITEM? VPP,CHANnel1;:MEASure:ITEM? VRMS,CHANnel1;:MEASure:ITEM? FREQuency,CHANnel1` |  | yes |
| `Get_Stats_CH1` | `:MEASure:ITEM? VPP,CHANnel1;:MEASure:ITEM? VRMS,CHANnel1;:MEASure:ITEM? FREQuency,CHANnel1;:MEASure:ITEM? PDUTy,CHANnel1` |  |  |
| `measure_2` | `:MEASure:ITEM? VPP,CHANnel2;:MEASure:ITEM? VRMS,CHANnel2;:MEASure:ITEM? FREQuency,CHANnel2` |  | yes |
| `Get_Stats_CH2` | `:MEASure:ITEM? VPP,CHANnel2;:MEASure:ITEM? VRMS,CHANnel2;:MEASure:ITEM? FREQuency,CHANnel2;:MEASure:ITEM? PDUTy,CHANnel2` |  |  |
| `measure_3` | `:MEASure:ITEM? VPP,CHANnel3;:MEASure:ITEM? VRMS,CHANnel3;:MEASure:ITEM? FREQuency,CHANnel3` |  | yes |
| `Get_Stats_CH3` | `:MEASure:ITEM? VPP,CHANnel3;:MEASure:ITEM? VRMS,CHANnel3;:MEASure:ITEM? FREQuency,CHANnel3;:MEASure:ITEM? PDUTy,CHANnel3` |  |  |
| `measure_4` | `:MEASure:ITEM? VPP,CHANnel4;:MEASure:ITEM? VRMS,CHANnel4;:MEASure:ITEM? FREQuency,CHANnel4` |  | yes |
| `Get_Stats_CH4` | `:MEASure:ITEM? VPP,CHANnel4;:MEASure:ITEM? VRMS,CHANnel4;:MEASure:ITEM? FREQuency,CHANnel4;:MEASure:ITEM? PDUTy,CHANnel4` |  |  |
| `Get_Measure_Source` | `:MEASure:SOURce?` |  | yes |
| `Get_Measure_Statistic_Display` | `:MEASure:STATistic:DISPlay?` |  | yes |
| `Get_Measure_Statistic_Item` | `:MEASure:STATistic:ITEM?` |  | yes |
| `Get_Measure_Statistic_Mode` | `:MEASure:STATistic:MODE?` |  | yes |
| `Get_Mod_Am_Depth` | `:MOD:AM:DEPTh?` |  | yes |
| `Get_Mod_Am_Internal_Frequency` | `:MOD:AM:INTernal:FREQuency?` |  | yes |
| `Get_Mod_Am_Internal_Function` | `:MOD:AM:INTernal:FUNCtion?` |  | yes |
| `Get_Mod_Am` | `:MOD:AM?` |  | yes |
| `Get_Mod_Fm_Deviation` | `:MOD:FM:DEVIation?` |  | yes |
| `Get_Mod_Fm_Internal_Frequency` | `:MOD:FM:INTernal:FREQuency?` |  | yes |
| `Get_Mod_Fm_Internal_Function` | `:MOD:FM:INTernal:FUNCtion?` |  | yes |
| `Get_Mod_Fm` | `:MOD:FM?` |  | yes |
| `Get_Mod_Statistic` | `:MOD:STATe?` |  | yes |
| `Get_Mod_Type` | `:MOD:TYPe?` |  | yes |
| `Get_Output_Impedance` | `:OUTPut:IMPedance?` |  | yes |
| `Get_Phase_Adjust` | `:PHASe:ADJust?` |  | yes |
| `Get_Pulse_Dcycle` | `:PULSe:DCYCle?` |  | yes |
| `Get_Reference_Color` | `:REFerence1:COLor?` |  | yes |
| `Get_Reference_Enable` | `:REFerence1:ENABle?` |  | yes |
| `Get_Reference_Source` | `:REFerence1:SOURce?` |  | yes |
| `Get_Reference_Voffset` | `:REFerence1:VOFFset?` |  | yes |
| `Get_Reference_Vscale` | `:REFerence1:VSCale?` |  | yes |
| `Get_Reference_Display` | `:REFerence:DISPlay?` |  | yes |
| `Get_Storage_Image_Color` | `:STORage:IMAGe:COLor?` |  | yes |
| `Get_Storage_Image_Invert` | `:STORage:IMAGe:INVERT?` |  | yes |
| `Get_System_Autoscale` | `:SYSTem:AUToscale?` |  | yes |
| `Get_System_Beeper` | `:SYSTem:BEEPer?` |  | yes |
| `Get_System_Error_Next` | `:SYSTem:ERRor:NEXT?` |  | yes |
| `Get_System_Gam` | `:SYSTem:GAM?` |  | yes |
| `Get_System_Language` | `:SYSTem:LANGuage?` |  | yes |
| `Get_System_Locked` | `:SYSTem:LOCKed?` |  | yes |
| `Get_System_Pon` | `:SYSTem:PON?` |  | yes |
| `Get_System_Ram` | `:SYSTem:RAM?` |  | yes |
| `Get_Timebase_Delay_Enable` | `:TIMebase:DELay:ENABle?` |  | yes |
| `Get_Timebase_Delay_Offset` | `:TIMebase:DELay:OFFSet?` |  | yes |
| `Get_Timebase_Delay_Scale` | `:TIMebase:DELay:SCALe?` |  | yes |
| `Get_Timebase_Main_Offset` | `:TIMebase:MAIN:OFFSet?` |  | yes |
| `Get_Timebase_Main_Scale` | `:TIMebase:MAIN:SCALe?` |  | yes |
| `timebase_settings` | `:TIMebase:MAIN:SCALe?;:TIMebase:MAIN:OFFSet?` |  | yes |
| `Get_Timebase_Mode` | `:TIMebase:MODE?` |  | yes |
| `Get_Trigger_Coupling` | `:TRIGger:COUPling?` |  | yes |
| `Get_Trigger_Delay_Sa` | `:TRIGger:DELay:SA?` |  | yes |
| `Get_Trigger_Delay_Sb` | `:TRIGger:DELay:SB?` |  | yes |
| `Get_Trigger_Delay_Slopa` | `:TRIGger:DELay:SLOPA?` |  | yes |
| `Get_Trigger_Delay_Slopb` | `:TRIGger:DELay:SLOPB?` |  | yes |
| `Get_Trigger_Delay_Tlower` | `:TRIGger:DELay:TLOWer?` |  | yes |
| `Get_Trigger_Delay_Tupper` | `:TRIGger:DELay:TUPPer?` |  | yes |
| `Get_Trigger_Delay_Type` | `:TRIGger:DELay:TYPe?` |  | yes |
| `Get_Trigger_Duration_Source` | `:TRIGger:DURATion:SOURce?` |  | yes |
| `Get_Trigger_Duration_Tlower` | `:TRIGger:DURATion:TLOWer?` |  | yes |
| `Get_Trigger_Duration_Tupper` | `:TRIGger:DURATion:TUPPer?` |  | yes |
| `Get_Trigger_Duration_Type` | `:TRIGger:DURATion:TYPe?` |  | yes |
| `Get_Trigger_Duration_When` | `:TRIGger:DURATion:WHEN?` |  | yes |
| `Get_Trigger_Edge_Level` | `:TRIGger:EDGe:LEVel?` |  | yes |
| `Get_Trigger_Edge_Slope` | `:TRIGger:EDGe:SLOPe?` |  | yes |
| `Get_Trigger_Edge_Source` | `:TRIGger:EDGe:SOURce?` |  | yes |
| `Get_Trigger_Holdoff` | `:TRIGger:HOLDoff?` |  | yes |
| `Get_Trigger_Iic_Address` | `:TRIGger:IIC:ADDRess?` |  | yes |
| `Get_Trigger_Iic_Awidth` | `:TRIGger:IIC:AWIDth?` |  | yes |
| `Get_Trigger_Iic_Clevel` | `:TRIGger:IIC:CLEVel?` |  | yes |
| `Get_Trigger_Iic_Data` | `:TRIGger:IIC:DATA?` |  | yes |
| `Get_Trigger_Iic_Direction` | `:TRIGger:IIC:DIRection?` |  | yes |
| `Get_Trigger_Iic_Dlevel` | `:TRIGger:IIC:DLEVel?` |  | yes |
| `Get_Trigger_Iic_Scl` | `:TRIGger:IIC:SCL?` |  | yes |
| `Get_Trigger_Iic_Sda` | `:TRIGger:IIC:SDA?` |  | yes |
| `Get_Trigger_Iic_When` | `:TRIGger:IIC:WHEN?` |  | yes |
| `Get_Trigger_Mode` | `:TRIGger:MODE?` |  | yes |
| `trigger_settings` | `:TRIGger:MODE?;:TRIGger:EDGe:LEVel?;:TRIGger:EDGe:SOURce?` |  | yes |
| `Get_Trigger_Nedge_Edge` | `:TRIGger:NEDGe:EDGE?` |  | yes |
| `Get_Trigger_Nedge_Idle` | `:TRIGger:NEDGe:IDLE?` |  | yes |
| `Get_Trigger_Nedge_Level` | `:TRIGger:NEDGe:LEVel?` |  | yes |
| `Get_Trigger_Nedge_Slope` | `:TRIGger:NEDGe:SLOPe?` |  | yes |
| `Get_Trigger_Nedge_Source` | `:TRIGger:NEDGe:SOURce?` |  | yes |
| `Get_Trigger_Nreject` | `:TRIGger:NREJect?` |  | yes |
| `Get_Trigger_Pattern_Level` | `:TRIGger:PATTern:LEVel?` |  | yes |
| `Get_Trigger_Pattern_Pattern` | `:TRIGger:PATTern:PATTern?` |  | yes |
| `Get_Trigger_Positive` | `:TRIGger:POSition?` |  | yes |
| `Get_Trigger_Pulse_Level` | `:TRIGger:PULSe:LEVel?` |  | yes |
| `Get_Trigger_Pulse_Lwidth` | `:TRIGger:PULSe:LWIDth?` |  | yes |
| `Get_Trigger_Pulse_Source` | `:TRIGger:PULSe:SOURce?` |  | yes |
| `Get_Trigger_Pulse_Uwidth` | `:TRIGger:PULSe:UWIDth?` |  | yes |
| `Get_Trigger_Pulse_When` | `:TRIGger:PULSe:WHEN?` |  | yes |
| `Get_Trigger_Pulse_Width` | `:TRIGger:PULSe:WIDTh?` |  | yes |
| `Get_Trigger_Runt_Alevel` | `:TRIGger:RUNT:ALEVel?` |  | yes |
| `Get_Trigger_Runt_Blevel` | `:TRIGger:RUNT:BLEVel?` |  | yes |
| `Get_Trigger_Runt_Polarity` | `:TRIGger:RUNT:POLarity?` |  | yes |
| `Get_Trigger_Runt_Source` | `:TRIGger:RUNT:SOURce?` |  | yes |
| `Get_Trigger_Runt_When` | `:TRIGger:RUNT:WHEN?` |  | yes |
| `Get_Trigger_Runt_Wlower` | `:TRIGger:RUNT:WLOWer?` |  | yes |
| `Get_Trigger_Runt_Wupper` | `:TRIGger:RUNT:WUPPer?` |  | yes |
| `Get_Trigger_Shold_Csrc` | `:TRIGger:SHOLd:CSrc?` |  | yes |
| `Get_Trigger_Shold_Dsrc` | `:TRIGger:SHOLd:DSrc?` |  | yes |
| `Get_Trigger_Shold_Htime` | `:TRIGger:SHOLd:HTIMe?` |  | yes |
| `Get_Trigger_Shold_Pattern` | `:TRIGger:SHOLd:PATTern?` |  | yes |
| `Get_Trigger_Shold_Slope` | `:TRIGger:SHOLd:SLOPe?` |  | yes |
| `Get_Trigger_Shold_Stime` | `:TRIGger:SHOLd:STIMe?` |  | yes |
| `Get_Trigger_Shold_Type` | `:TRIGger:SHOLd:TYPe?` |  | yes |
| `Get_Trigger_Slope_Alevel` | `:TRIGger:SLOPe:ALEVel?` |  | yes |
| `Get_Trigger_Slope_Blevel` | `:TRIGger:SLOPe:BLEVel?` |  | yes |
| `Get_Trigger_Slope_Source` | `:TRIGger:SLOPe:SOURce?` |  | yes |
| `Get_Trigger_Slope_Time` | `:TRIGger:SLOPe:TIME?` |  | yes |
| `Get_Trigger_Slope_Tlower` | `:TRIGger:SLOPe:TLOWer?` |  | yes |
| `Get_Trigger_Slope_Tupper` | `:TRIGger:SLOPe:TUPPer?` |  | yes |
| `Get_Trigger_Slope_When` | `:TRIGger:SLOPe:WHEN?` |  | yes |
| `Get_Trigger_Slope_Windows` | `:TRIGger:SLOPe:WINDow?` |  | yes |
| `Get_Trigger_Spi_Clevel` | `:TRIGger:SPI:CLEVel?` |  | yes |
| `Get_Trigger_Spi_Csrc` | `:TRIGger:SPI:CS?` |  | yes |
| `Get_Trigger_Spi_Data` | `:TRIGger:SPI:DATA?` |  | yes |
| `Get_Trigger_Spi_Dlevel` | `:TRIGger:SPI:DLEVel?` |  | yes |
| `Get_Trigger_Spi_Mode` | `:TRIGger:SPI:MODE?` |  | yes |
| `Get_Trigger_Spi_Scl` | `:TRIGger:SPI:SCL?` |  | yes |
| `Get_Trigger_Spi_Sda` | `:TRIGger:SPI:SDA?` |  | yes |
| `Get_Trigger_Spi_Slevel` | `:TRIGger:SPI:SLEVel?` |  | yes |
| `Get_Trigger_Spi_Slope` | `:TRIGger:SPI:SLOPe?` |  | yes |
| `Get_Trigger_Spi_Timebase` | `:TRIGger:SPI:TIMeout?` |  | yes |
| `Get_Trigger_Spi_When` | `:TRIGger:SPI:WHEN?` |  | yes |
| `Get_Trigger_Spi_Width` | `:TRIGger:SPI:WIDTh?` |  | yes |
| `Get_Status` | `:TRIGger:STATus?` |  |  |
| `Get_Trigger_Sweep` | `:TRIGger:SWEep?` |  | yes |
| `Get_Trigger_Timebase_Slope` | `:TRIGger:TIMeout:SLOPe?` |  | yes |
| `Get_Trigger_Timebase_Source` | `:TRIGger:TIMeout:SOURce?` |  | yes |
| `Get_Trigger_Timebase_Timebase` | `:TRIGger:TIMeout:TIMe?` |  | yes |
| `Get_Trigger_Video_Level` | `:TRIGger:VIDeo:LEVel?` |  | yes |
| `Get_Trigger_Video_Line` | `:TRIGger:VIDeo:LINE?` |  | yes |
| `Get_Trigger_Video_Mode` | `:TRIGger:VIDeo:MODE?` |  | yes |
| `Get_Trigger_Video_Polarity` | `:TRIGger:VIDeo:POLarity?` |  | yes |
| `Get_Trigger_Video_Source` | `:TRIGger:VIDeo:SOURce?` |  | yes |
| `Get_Trigger_Video_Standard` | `:TRIGger:VIDeo:STANdard?` |  | yes |
| `Get_Trigger_Windows_Alevel` | `:TRIGger:WINDows:ALEVel?` |  | yes |
| `Get_Trigger_Windows_Blevel` | `:TRIGger:WINDows:BLEVel?` |  | yes |
| `Get_Trigger_Windows_Positive` | `:TRIGger:WINDows:POSition?` |  | yes |
| `Get_Trigger_Windows_Slope` | `:TRIGger:WINDows:SLOPe?` |  | yes |
| `Get_Trigger_Windows_Source` | `:TRIGger:WINDows:SOURce?` |  | yes |
| `Get_Trigger_Windows_Timebase` | `:TRIGger:WINDows:TIMe?` |  | yes |
| `Get_Voltage_Level_Immediate_Amplitude` | `:VOLTage:LEVel:IMMediate:AMPLitude?` |  | yes |
| `Get_Immediate_Offset` | `:VOLTage:LEVel:IMMediate:OFFSet?` |  | yes |
| `Get_Voltage_Offset` | `:VOLTage:OFFSet?` |  | yes |
| `Get_Waveform_Data` | `:WAVeform:DATA?` |  |  |
| `Get_Waveform_Format` | `:WAVeform:FORMat?` |  | yes |
| `Get_Waveform_Mode` | `:WAVeform:MODE?` |  | yes |
| `Get_Waveform_Preamble` | `:WAVeform:PREamble?` |  | yes |
| `waveform_1` | `:WAVeform:SOURce CHANnel1;:WAVeform:MODE NORMal;:WAVeform:FORMat ASCii;:WAVeform:DATA?;:WAVeform:XORigin?;:WAVeform:XINCrement?` |  | yes |
| `waveform_2` | `:WAVeform:SOURce CHANnel2;:WAVeform:MODE NORMal;:WAVeform:FORMat ASCii;:WAVeform:DATA?;:WAVeform:XORigin?;:WAVeform:XINCrement?` |  | yes |
| `waveform_3` | `:WAVeform:SOURce CHANnel3;:WAVeform:MODE NORMal;:WAVeform:FORMat ASCii;:WAVeform:DATA?;:WAVeform:XORigin?;:WAVeform:XINCrement?` |  | yes |
| `waveform_4` | `:WAVeform:SOURce CHANnel4;:WAVeform:MODE NORMal;:WAVeform:FORMat ASCii;:WAVeform:DATA?;:WAVeform:XORigin?;:WAVeform:XINCrement?` |  | yes |
| `Get_Waveform_Source` | `:WAVeform:SOURce?` |  | yes |
| `Get_Waveform_Start` | `:WAVeform:STARt?` |  | yes |
| `Get_Waveform_Stop` | `:WAVeform:STOP?` |  | yes |
| `Get_XInc` | `:WAVeform:XINC?` |  |  |
| `Get_Waveform_Xorigin` | `:WAVeform:XORigin?` |  | yes |
| `Get_Waveform_Xreference` | `:WAVeform:XREFerence?` |  | yes |
| `Get_YInc` | `:WAVeform:YINC?` |  |  |
| `Get_YOrigin` | `:WAVeform:YORigin?` |  |  |
| `Get_YRef` | `:WAVeform:YREFerence?` |  |  |
