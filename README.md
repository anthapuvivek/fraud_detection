output of the code
TRAIN shape: (17524, 35)
TEST shape: (1000, 35)
LogTimestamp	MessageType	BankA_Name	BankA_BIC	Counterparty_BIC	Intermediary_BIC	TxnReference_TRN	UETR_UUID	ValueDate	Currency	...	TxnDayOfWeek	AmountInUSD	RelativeAmountToAvg	IsRepeatBeneficiary	CounterpartyRegion	TxnFrequencyLast7Days	TotalAmountLast7Days	RandomID	TransactionNoteLength	IsFraud
0	2025-09-07T00:52:00	MT103	Bank A	BANKAUS33	CITIUS33XXX	NaN	TRN2509070087	NaN	2025-09-08	GBP	...	Sunday	33215.4250	0.927124	0.0	AS	2.0	63551.088957	460032	13.0	1.0
1	2025-09-03T14:00:00	NaN	Bank A	BANKAUS33	HSBCGB2LXXX	NaN	TRN2509030030	NaN	2025-09-04	JPY	...	Wednesday	754159.2000	12.060000	0.0	NaN	2.0	446745.900000	37417faf	50.0	1.0
2	2025-08-26T22:13:00	pacs.009	Bank A	BANKAUS33	HSBCGB2LXXX	CITIUS33XXX	TRN2508260062	118a70e2-bddb-4f81-9aa3-0c265dc07e62	2025-08-26	GBP	...	Tuesday	24356.5000	0.679850	0.0	OC	5.0	NaN	759347	13.0	0.0
3	2025-08-14T07:18:00	MT202	Bank A	BANKAUS33	BOFAUS3NXXX	NaN	TRN2508140038	NaN	2025-08-14	GBP	...	Thursday	38869.1250	1.084933	0.0	AS	6.0	258081.087811	601157	13.0	0.0
4	2025-09-08T16:11:00	pacs.008	Bank A	BANKAUS33	BARCGB22XXX	NaN	TRN2509080092	868dffde-5b52-4ab2-818f-e40d076b9044	2025-09-08	CAD	...	Monday	10473.2475	0.538421	0.0	EU	0.0	0.000000	271836	13.0	0.0
5 rows × 35 columns


Train dtypes and null counts:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 17524 entries, 0 to 17523
Data columns (total 35 columns):
 #   Column                    Non-Null Count  Dtype         
---  ------                    --------------  -----         
 0   LogTimestamp              17171 non-null  object        
 1   MessageType               16942 non-null  object        
 2   BankA_Name                17161 non-null  object        
 3   BankA_BIC                 17160 non-null  object        
 4   Counterparty_BIC          16892 non-null  object        
 5   Intermediary_BIC          4860 non-null   object        
 6   TxnReference_TRN          17210 non-null  object        
 7   UETR_UUID                 5317 non-null   object        
 8   ValueDate                 17130 non-null  datetime64[ns]
 9   Currency                  17055 non-null  object        
 10  Amount                    17072 non-null  float64       
 11  Charges                   17007 non-null  object        
 12  Status                    17048 non-null  object        
 13  PurposeCode               17027 non-null  object        
 14  RemittanceInfo            17004 non-null  object        
 15  OrderingCustomer_Name     16841 non-null  object        
 16  OrderingCustomer_Address  17031 non-null  object        
 17  OrderingCustomer_Country  17036 non-null  object        
 18  OrderingCustomer_Account  16928 non-null  float64       
 19  Beneficiary_Name          16687 non-null  object        
 20  Beneficiary_Address       16956 non-null  object        
 21  Beneficiary_Country       17056 non-null  object        
 22  Beneficiary_Account       16995 non-null  float64       
 23  IsHighRiskCountry         16750 non-null  float64       
 24  TxnHour                   17189 non-null  float64       
 25  TxnDayOfWeek              17180 non-null  object        
 26  AmountInUSD               17086 non-null  float64       
 27  RelativeAmountToAvg       17060 non-null  float64       
 28  IsRepeatBeneficiary       16769 non-null  float64       
 29  CounterpartyRegion        13015 non-null  object        
 30  TxnFrequencyLast7Days     16977 non-null  float64       
 31  TotalAmountLast7Days      16991 non-null  float64       
 32  RandomID                  17186 non-null  object        
 33  TransactionNoteLength     16975 non-null  float64       
 34  IsFraud                   16875 non-null  float64       
dtypes: datetime64[ns](1), float64(12), object(22)
memory usage: 4.7+ MB
None
LogTimestamp                  353
MessageType                   582
BankA_Name                    363
BankA_BIC                     364
Counterparty_BIC              632
Intermediary_BIC            12664
TxnReference_TRN              314
UETR_UUID                   12207
ValueDate                     394
Currency                      469
Amount                        452
Charges                       517
Status                        476
PurposeCode                   497
RemittanceInfo                520
OrderingCustomer_Name         683
OrderingCustomer_Address      493
OrderingCustomer_Country      488
OrderingCustomer_Account      596
Beneficiary_Name              837
Beneficiary_Address           568
Beneficiary_Country           468
Beneficiary_Account           529
IsHighRiskCountry             774
TxnHour                       335
TxnDayOfWeek                  344
AmountInUSD                   438
RelativeAmountToAvg           464
IsRepeatBeneficiary           755
CounterpartyRegion           4509
TxnFrequencyLast7Days         547
TotalAmountLast7Days          533
RandomID                      338
TransactionNoteLength         549
IsFraud                       649
dtype: int64
Using 'IsFraud' as the target variable
Target variable distribution:
IsFraud
0    13688
1     3836
Name: count, dtype: int64
Using 'TxnReference_TRN' as test ID column
Training features shape before encoding: (17524, 40)
Test features shape before encoding: (1000, 41)
Removing datetime columns: ['ValueDate']
Combined features shape after encoding: (18524, 1141)
Final training features shape: (17524, 1141)
Final test features shape: (1000, 1141)
Accuracy: 0.9960057061340941
Precision: 0.9833119383825417
Recall: 0.9986962190352021
F1 Score: 0.9909443725743855
AUC: 0.9975491013054


TxnHour                        0.136785
is_night_time                  0.102787
is_business_hours              0.046329
amount_log                     0.032906
Amount                         0.031811
AmountInUSD                    0.029216
RelativeAmountToAvg            0.028767
amount_sqrt                    0.026662
TotalAmountLast7Days           0.022042
OrderingCustomer_Account       0.020593
Beneficiary_Account            0.013231
TxnFrequencyLast7Days          0.011113
OrderingCustomer_Country_SG    0.009733
MessageType_pacs.009           0.008638
Status_ACK                     0.008106
TransactionNoteLength          0.007158
PurposeCode_TREA               0.004806
TxnDayOfWeek_Thursday          0.004194
PurposeCode_SALA               0.004192
is_high_amount                 0.004137
dtype: float64
TxnReference_TRN	Fraud_Prediction	Fraud_Probability
0	TRN2508070022	0	0.474942
1	TRN2509080089	0	0.265000
2	TRN2508220055	0	0.000000
3	TRN2508060020	0	0.168291
4	TRN2508260062	0	0.180000
Saved test predictions to test_predictions_bankA.csv

