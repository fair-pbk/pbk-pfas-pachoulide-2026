# pbk_pfas_pachoulide_2026

## Creators

*not specified*

## Overview

| key                          | value                                         |
|:-----------------------------|:----------------------------------------------|
| Modelled species/orgamism(s) | http://purl.obolibrary.org/obo/NCBITaxon_9606 |
| Model chemical(s)            | http://purl.obolibrary.org/obo/CHEBI_35549    |
| Input route(s)               | 1 (oral)                                      |
| Time resolution              | d                                             |
| Amounts unit                 | ug                                            |
| Volume unit                  | L                                             |
| Number of compartments       | 14                                            |
| Number of species            | 14                                            |
| Number of parameters         | 88 (40 external / 48 internal)                |

## Diagram

![Diagram](pbk_pfas_pachoulide_2026.report.svg)

## Compartments

| id                            | name                          | unit   | model qualifier                            |
|:------------------------------|:------------------------------|:-------|:-------------------------------------------|
| Intestine_lumen               | intestine lumen               | L      | http://purl.obolibrary.org/obo/PBPKO_00478 |
| Intestine_tissue              | intestine tissue              | L      | http://purl.obolibrary.org/obo/PBPKO_00477 |
| Liver_extracellular           | liver extracellular           | L      | http://purl.obolibrary.org/obo/PBPKO_00558 |
| Liver_intracellular           | liver intracellular           | L      | http://purl.obolibrary.org/obo/PBPKO_00558 |
| Plasma                        | blood plasma                  | L      | http://purl.obolibrary.org/obo/PBPKO_00488 |
| Kidney_proximal_tubule_tissue | kidney proximal tubule tissue | L      | http://purl.obolibrary.org/obo/PBPKO_00557 |
| Kidney_proximal_tubule_lumen  | kidney proximal tubule lumen  | L      | http://purl.obolibrary.org/obo/PBPKO_00557 |
| Kidney_rest_tissue            | kidney rest of kidney tissue  | L      | http://purl.obolibrary.org/obo/PBPKO_00557 |
| Kidney_rest_lumen             | kidney rest of kidney lumen   | L      | http://purl.obolibrary.org/obo/PBPKO_00557 |
| Adipose                       | adipose                       | L      | http://purl.obolibrary.org/obo/PBPKO_00460 |
| Rest                          | rest-of-body                  | L      | http://purl.obolibrary.org/obo/PBPKO_00450 |
| Feces                         | feces                         | L      | http://purl.obolibrary.org/obo/PBPKO_00555 |
| Urine                         | urine                         | L      | http://purl.obolibrary.org/obo/PBPKO_00556 |
| Menstrual                     | menstrual plasma              | L      | *not specified*                            |

## Species

| id                             | name                                              | unit   | model qualifier                            |
|:-------------------------------|:--------------------------------------------------|:-------|:-------------------------------------------|
| AIntestine_lumen               | amount of chemical in intestinal lumen            | ug     | http://purl.obolibrary.org/obo/PBPKO_00496 |
| AIntestine_tissue              | amount of chemical in intestinal tissue           | ug     | http://purl.obolibrary.org/obo/PBPKO_00496 |
| ALiver_extracellular           | amount of chemical in liver extracellular         | ug     | http://purl.obolibrary.org/obo/PBPKO_00497 |
| ALiver_intracellular           | amount of chemical in liver intracellular         | ug     | http://purl.obolibrary.org/obo/PBPKO_00497 |
| APlasma                        | amount of chemical in plasma                      | ug     | http://purl.obolibrary.org/obo/PBPKO_00502 |
| AKidney_proximal_tubule_tissue | amount of chemical in kidney tubule tissue        | ug     | http://purl.obolibrary.org/obo/PBPKO_00498 |
| AKidney_proximal_tubule_lumen  | amount of chemical in kidney tubule lumen         | ug     | http://purl.obolibrary.org/obo/PBPKO_00498 |
| AKidney_rest_tissue            | amount of chemical in rest kidney tissue          | ug     | http://purl.obolibrary.org/obo/PBPKO_00498 |
| AKidney_rest_lumen             | amount of chemical in rest kidney lumen           | ug     | http://purl.obolibrary.org/obo/PBPKO_00498 |
| AAdipose                       | amount of chemical in adipose                     | ug     | http://purl.obolibrary.org/obo/PBPKO_00550 |
| ARest                          | amount of chemical in rest-of-body                | ug     | http://purl.obolibrary.org/obo/PBPKO_00501 |
| AFeces                         | cumulative amount of chemical in feces            | ug     | http://purl.obolibrary.org/obo/PBPKO_00273 |
| AUrine                         | cumulative amount of chemical in urine            | ug     | http://purl.obolibrary.org/obo/PBPKO_00272 |
| AMenstrual                     | cumulative amount of chemical in menstrual plasma | ug     | *not specified*                            |

## Transfer equations

| id   | from                           | to                             | equation                                                                        |
|:-----|:-------------------------------|:-------------------------------|:--------------------------------------------------------------------------------|
| J1_  | AIntestine_lumen               | AIntestine_tissue              | CL_I * AIntestine_lumen / VIntestine_lumen                                      |
| J2_  | AIntestine_tissue              | ALiver_extracellular           | QIntestine * (AIntestine_tissue / VIntestine_tissue / PIntestine)               |
| J3_  | ALiver_extracellular           | ALiver_intracellular           | CL_L * (ALiver_extracellular / VLiver_extracellular)                            |
| J4_  | ALiver_intracellular           | AIntestine_lumen               | CL_excretion_L * (ALiver_intracellular / VLiver_intracellular)                  |
| J5_  | ALiver_extracellular           | APlasma                        | (QIntestine + QLiver) * (ALiver_extracellular / VLiver_extracellular / PLiver)  |
| J6_  | APlasma                        | ALiver_extracellular           | QLiver * (APlasma / VPlasma)                                                    |
| J7_  | APlasma                        | AIntestine_tissue              | QIntestine * (APlasma / VPlasma)                                                |
| J8_  | APlasma                        | AKidney_proximal_tubule_tissue | QKidney * (APlasma / VPlasma)                                                   |
| J9_  | APlasma                        | AAdipose                       | QAdipose * (APlasma / VPlasma)                                                  |
| J10_ | APlasma                        | ARest                          | QRest * (APlasma / VPlasma)                                                     |
| J11_ | APlasma                        | AKidney_proximal_tubule_lumen  | GFR * (APlasma / VPlasma) * fup                                                 |
| J12_ | AAdipose                       | APlasma                        | QAdipose * (AAdipose / VAdipose / PAdipose)                                     |
| J13_ | ARest                          | APlasma                        | QRest * (ARest / VRest / PRest)                                                 |
| J14_ | AKidney_rest_tissue            | APlasma                        | QKidney * (AKidney_rest_tissue / VKidney_rest_tissue / PKidney)                 |
| J15_ | AKidney_proximal_tubule_tissue | AKidney_rest_tissue            | QKidney * (AKidney_proximal_tubule_tissue / VKidney_proximal_tubule_tissue)     |
| J16_ | AKidney_proximal_tubule_lumen  | AKidney_rest_lumen             | QTubule * (AKidney_proximal_tubule_lumen / VKidney_proximal_tubule_lumen)       |
| J17_ | AKidney_proximal_tubule_lumen  | AKidney_proximal_tubule_tissue | CL_reabsorption * AKidney_proximal_tubule_lumen / VKidney_proximal_tubule_lumen |
| J18_ | AIntestine_lumen               | AFeces                         | kfe * AIntestine_lumen                                                          |
| J19_ | AKidney_rest_lumen             | AUrine                         | QUrine * (AKidney_rest_lumen / VKidney_rest_lumen)                              |
| J20_ | APlasma                        | AMenstrual                     | CL_menses * (APlasma / VPlasma)                                                 |

## ODEs

| species                        | equation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|:-------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AIntestine_lumen               | d[AIntestine_lumen]/dt = - CL_I * AIntestine_lumen / VIntestine_lumen                         + CL_excretion_L * (ALiver_intracellular / VLiver_intracellular)                         - kfe * AIntestine_lumen                                                                                                                                                                                                                                                                                                                                                                                                                             |
| AIntestine_tissue              | d[AIntestine_tissue]/dt = CL_I * AIntestine_lumen / VIntestine_lumen                          - QIntestine * (AIntestine_tissue / VIntestine_tissue / PIntestine)                          + QIntestine * (APlasma / VPlasma)                                                                                                                                                                                                                                                                                                                                                                                                               |
| ALiver_extracellular           | d[ALiver_extracellular]/dt = QIntestine * (AIntestine_tissue / VIntestine_tissue / PIntestine)                             - CL_L * (ALiver_extracellular / VLiver_extracellular)                             - (QIntestine + QLiver) * (ALiver_extracellular / VLiver_extracellular / PLiver)                             + QLiver * (APlasma / VPlasma)                                                                                                                                                                                                                                                                                   |
| ALiver_intracellular           | d[ALiver_intracellular]/dt = CL_L * (ALiver_extracellular / VLiver_extracellular)                             - CL_excretion_L * (ALiver_intracellular / VLiver_intracellular)                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| APlasma                        | d[APlasma]/dt = (QIntestine + QLiver) * (ALiver_extracellular / VLiver_extracellular / PLiver)                - QLiver * (APlasma / VPlasma)                - QIntestine * (APlasma / VPlasma)                - QKidney * (APlasma / VPlasma)                - QAdipose * (APlasma / VPlasma)                - QRest * (APlasma / VPlasma)                - GFR * (APlasma / VPlasma) * fup                + QAdipose * (AAdipose / VAdipose / PAdipose)                + QRest * (ARest / VRest / PRest)                + QKidney * (AKidney_rest_tissue / VKidney_rest_tissue / PKidney)                - CL_menses * (APlasma / VPlasma) |
| AKidney_proximal_tubule_tissue | d[AKidney_proximal_tubule_tissue]/dt = QKidney * (APlasma / VPlasma)                                       - QKidney * (AKidney_proximal_tubule_tissue / VKidney_proximal_tubule_tissue)                                       + CL_reabsorption * AKidney_proximal_tubule_lumen / VKidney_proximal_tubule_lumen                                                                                                                                                                                                                                                                                                                            |
| AKidney_proximal_tubule_lumen  | d[AKidney_proximal_tubule_lumen]/dt = GFR * (APlasma / VPlasma) * fup                                      - QTubule * (AKidney_proximal_tubule_lumen / VKidney_proximal_tubule_lumen)                                      - CL_reabsorption * AKidney_proximal_tubule_lumen / VKidney_proximal_tubule_lumen                                                                                                                                                                                                                                                                                                                               |
| AKidney_rest_tissue            | d[AKidney_rest_tissue]/dt = - QKidney * (AKidney_rest_tissue / VKidney_rest_tissue / PKidney)                            + QKidney * (AKidney_proximal_tubule_tissue / VKidney_proximal_tubule_tissue)                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| AKidney_rest_lumen             | d[AKidney_rest_lumen]/dt = QTubule * (AKidney_proximal_tubule_lumen / VKidney_proximal_tubule_lumen)                           - QUrine * (AKidney_rest_lumen / VKidney_rest_lumen)                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| AAdipose                       | d[AAdipose]/dt = QAdipose * (APlasma / VPlasma)                 - QAdipose * (AAdipose / VAdipose / PAdipose)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ARest                          | d[ARest]/dt = QRest * (APlasma / VPlasma)              - QRest * (ARest / VRest / PRest)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| AFeces                         | d[AFeces]/dt = kfe * AIntestine_lumen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| AUrine                         | d[AUrine]/dt = QUrine * (AKidney_rest_lumen / VKidney_rest_lumen)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| AMenstrual                     | d[AMenstrual]/dt = CL_menses * (APlasma / VPlasma)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

## Assignment rules

| variable                       | assignment                                                                                    |
|:-------------------------------|:----------------------------------------------------------------------------------------------|
| Intestine_lumen                | VIntestine_lumen                                                                              |
| Intestine_tissue               | VIntestine_tissue                                                                             |
| Liver_extracellular            | VLiver_extracellular                                                                          |
| Liver_intracellular            | VLiver_intracellular                                                                          |
| Plasma                         | VPlasma                                                                                       |
| Kidney_proximal_tubule_tissue  | VKidney_proximal_tubule_tissue                                                                |
| Kidney_proximal_tubule_lumen   | VKidney_proximal_tubule_lumen                                                                 |
| Kidney_rest_tissue             | VKidney_rest_tissue                                                                           |
| Kidney_rest_lumen              | VKidney_rest_lumen                                                                            |
| Adipose                        | VAdipose                                                                                      |
| Rest                           | VRest                                                                                         |
| VBrainc                        | 1.45 / BW                                                                                     |
| VIntestine_lumen               | VIntestine_lumenc * BW                                                                        |
| VIntestine_tissue              | VIntestine_tissuec * BW                                                                       |
| VKidney                        | VKidneyc * BW                                                                                 |
| VKidney_proximal_tubule        | VKidney_proximal_tubulec * VKidney                                                            |
| VKidney_proximal_tubule_tissue | VKidney_proximal_tubule * VKidney_proximal_tubule_tissuec                                     |
| VKidney_proximal_tubule_lumen  | VKidney_proximal_tubule * VKidney_proximal_tubule_lumenc                                      |
| VKidney_rest_lumen             | (VKidney - VKidney_proximal_tubule) * VKidney_rest_lumenc                                     |
| VKidney_rest_tissue            | VKidney - VKidney_proximal_tubule_tissue - VKidney_proximal_tubule_lumen - VKidney_rest_lumen |
| VLiver                         | VLiverc * BW                                                                                  |
| VLiver_extracellular           | VLiver * VLiver_ecc                                                                           |
| VLiver_intracellular           | VLiver * VLiver_icc                                                                           |
| VAdipose                       | VAdiposec * BW / 0.9 + MAc / 0.9                                                              |
| VPlasma                        | VBloodc * (1 - HCT) * BW                                                                      |
| VRest                          | Vtotc * BW - (VIntestine_tissue + VLiver + VKidney + VAdipose + VPlasma)                      |
| QAdiposec                      | VAdiposec / 0.2 * 0.052                                                                       |
| QAdipose                       | QAdiposec / 0.96 * QC                                                                         |
| QIntestinec                    | VIntestine_tissuec / 0.014 * 0.144                                                            |
| QIntestine                     | QIntestinec / 0.96 * QC                                                                       |
| QLiverc                        | VLiverc / 0.0247 * 0.065                                                                      |
| QLiver                         | QLiverc / 0.96 * QC                                                                           |
| QKidneyc                       | VKidneyc / 0.00421 * 0.196                                                                    |
| QKidney                        | QKidneyc / 0.96 * QC                                                                          |
| QRest                          | QC - (QAdipose + QIntestine + QKidney + QLiver)                                               |
| PIntestine                     | PIntestinec * fup                                                                             |
| PKidney                        | PKidneyc * fup                                                                                |
| PLiver                         | PLiverc * fup                                                                                 |
| PAdipose                       | PAdiposec * fup                                                                               |
| PRest                          | PRestc * fup                                                                                  |
| QTubule                        | 0.36 * GFR                                                                                    |
| QUrine                         | 0.022 * BW                                                                                    |
| fu_PTL                         | PMR_PTL * fup / (1 + (PMR_PTL - 1) * fup)                                                     |
| fu_L_ec                        | PMR_L_ec * fup / (1 + (PMR_L_ec - 1) * fup)                                                   |
| fu_PT_ec                       | PMR_PT_ec * fup / (1 + (PMR_PT_ec - 1) * fup)                                                 |
| SA_SI                          | SA_SIc * BW                                                                                   |
| CL_I_passive                   | Papp_SI * SA_SI / 1000                                                                        |
| CL_OATP2B1_I                   | CL_OATP2B1_Ic * VIntestine_lumen                                                              |
| CL_I                           | CL_I_passive + CL_OATP2B1_I                                                                   |
| CL_OATP1B1                     | CL_OATP1B1c * VLiver_intracellular * fu_L_ec                                                  |
| CL_OATP1B3                     | CL_OATP1B3c * VLiver_intracellular * fu_L_ec                                                  |
| CL_OATP2B1_L                   | CL_OATP2B1_Lc * VLiver_intracellular * fu_L_ec                                                |
| CL_NTCP                        | CL_NTCPc * VLiver_intracellular * fu_L_ec                                                     |
| CL_excretion_L                 | CL_BSEPc * VLiver_intracellular                                                               |
| CL_L                           | CL_OATP1B1 + CL_OATP1B3 + CL_OATP2B1_L + CL_NTCP                                              |
| CL_OAT3                        | CL_OAT3c * VKidney_proximal_tubule * fu_PT_ec                                                 |
| CL_OAT1                        | CL_OAT1c * VKidney_proximal_tubule * fu_PT_ec                                                 |
| CL_OAT4                        | CL_OAT4c * VKidney_proximal_tubule * fu_PTL                                                   |
| CL_reabsorption                | piecewise(CL_OAT4 - CL_OAT1 - CL_OAT3, gt(CL_OAT4 - CL_OAT1 - CL_OAT3, 0), 0)                 |

## Parameters

| id                              | name                                                                               | unit            | model qualifier                            |
|:--------------------------------|:-----------------------------------------------------------------------------------|:----------------|:-------------------------------------------|
| BW                              | body weight                                                                        | kg              | http://purl.obolibrary.org/obo/PBPKO_00008 |
| QC                              | Plasma cardiac output                                                              | L/d             | http://purl.obolibrary.org/obo/PBPKO_00528 |
| HCT                             | hematocrit                                                                         | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00527 |
| VIntestine_lumenc               | volume fraction of intestine lumen                                                 | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00070 |
| VIntestine_tissuec              | volume fraction of intestine tissue                                                | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00070 |
| VLiverc                         | volume fraction of liver                                                           | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00078 |
| VLiver_icc                      | Fractional volume of intracellular space                                           | dimensionless   | *not specified*                            |
| VLiver_ecc                      | Fractional volume of extracellular space                                           | dimensionless   | *not specified*                            |
| VBrainc                         | volume fraction of brain                                                           | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00094 |
| VBloodc                         | volume fraction of blood                                                           | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00627 |
| VKidneyc                        | volume fraction of kidney                                                          | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00080 |
| VAdiposec                       | volume fraction of adipose tissue                                                  | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00086 |
| VKidney_proximal_tubulec        | Volume fraction of proximal tubule with respect to kidney volume                   | dimensionless   | *not specified*                            |
| VKidney_proximal_tubule_tissuec | Volume fraction of proximal tubule tissue with respect to proximal tubule volume   | dimensionless   | *not specified*                            |
| VKidney_proximal_tubule_lumenc  | Volume fraction of proximal tubule lumen with respect to proximal tubule volume    | dimensionless   | *not specified*                            |
| VKidney_rest_lumenc             | Volume fraction of rest kidney lumen rest kidney volume                            | dimensionless   | *not specified*                            |
| MAc                             | Adipose mass                                                                       | L/kg            | http://purl.obolibrary.org/obo/PBPKO_00086 |
| VIntestine_lumen                | volume of intestine lumen                                                          | L               | http://purl.obolibrary.org/obo/PBPKO_00524 |
| VIntestine_tissue               | volume of intestine tissue                                                         | L               | http://purl.obolibrary.org/obo/PBPKO_00524 |
| VKidney                         | volume of kidney                                                                   | L               | http://purl.obolibrary.org/obo/PBPKO_00079 |
| VKidney_proximal_tubule         | Proximal tubule volume                                                             | L               | *not specified*                            |
| VKidney_proximal_tubule_tissue  | volume of kidney proximal tubule tissue                                            | L               | http://purl.obolibrary.org/obo/PBPKO_00079 |
| VKidney_proximal_tubule_lumen   | volume of kidney proximal tubule lumen                                             | L               | http://purl.obolibrary.org/obo/PBPKO_00079 |
| VKidney_rest_lumen              | volume of rest of kidney lumen                                                     | L               | http://purl.obolibrary.org/obo/PBPKO_00079 |
| VKidney_rest_tissue             | volume of rest of kidney tissue                                                    | L               | http://purl.obolibrary.org/obo/PBPKO_00079 |
| VLiver                          | volume of liver                                                                    | L               | http://purl.obolibrary.org/obo/PBPKO_00077 |
| VLiver_extracellular            | volume of liver extracellular                                                      | L               | http://purl.obolibrary.org/obo/PBPKO_00077 |
| VLiver_intracellular            | volume of liver intracellular                                                      | L               | http://purl.obolibrary.org/obo/PBPKO_00077 |
| VAdipose                        | volume of adipose tissue                                                           | L               | http://purl.obolibrary.org/obo/PBPKO_00085 |
| VPlasma                         | volume of plasma                                                                   | L               | http://purl.obolibrary.org/obo/PBPKO_00103 |
| Vtotc                           | Fraction of body weight that contributes to distribution of the compound           | L/kg            | *not specified*                            |
| VRest                           | volume of restbody                                                                 | L               | http://purl.obolibrary.org/obo/PBPKO_00105 |
| QAdiposec                       | blood fraction to adipose tissue                                                   | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00033 |
| QAdipose                        | plasma flow to adipose                                                             | L/d             | http://purl.obolibrary.org/obo/PBPKO_00032 |
| QIntestinec                     | Blood flow fraction to intestine tissue                                            | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00017 |
| QIntestine                      | plasma flow to intestine                                                           | L/d             | http://purl.obolibrary.org/obo/PBPKO_00531 |
| QLiverc                         | blood fraction to liver                                                            | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00025 |
| QLiver                          | plasma flow to liver                                                               | L/d             | http://purl.obolibrary.org/obo/PBPKO_00024 |
| QKidneyc                        | blood fraction to kidney                                                           | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00027 |
| QKidney                         | plasma flow to kidney                                                              | L/d             | http://purl.obolibrary.org/obo/PBPKO_00026 |
| QRest                           | plasma flow to rest of the body                                                    | L/d             | http://purl.obolibrary.org/obo/PBPKO_00050 |
| PIntestinec                     | Partition coefficient plasma / intestine tissue before unbound-fraction adjustment | dimensionless   | *not specified*                            |
| PIntestine                      | Partition coefficient plasma / intestine tissue                                    | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00168 |
| fup                             | fraction unbound in plasma                                                         | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00591 |
| PKidneyc                        | Partition coefficient plasma / kidney before unbound-fraction adjustment           | dimensionless   | *not specified*                            |
| PKidney                         | Partition coefficient plasma / kidney                                              | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00171 |
| PLiverc                         | Partition coefficient plasma / liver before unbound-fraction adjustment            | dimensionless   | *not specified*                            |
| PLiver                          | Partition coefficient plasma / liver                                               | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00170 |
| PAdiposec                       | Partition coefficient plasma / adipose before unbound-fraction adjustment          | dimensionless   | *not specified*                            |
| PAdipose                        | Partition coefficient plasma / adipose                                             | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00174 |
| PRestc                          | Partition coefficient plasma / restbody before unbound-fraction adjustment         | dimensionless   | *not specified*                            |
| PRest                           | Partition coefficient plasma / Restbody                                            | dimensionless   | http://purl.obolibrary.org/obo/PBPKO_00518 |
| GFR                             | glomerular filtration rate                                                         | L/d             | http://purl.obolibrary.org/obo/PBPKO_00065 |
| kfe                             | fecal excretion                                                                    | /d              | http://purl.obolibrary.org/obo/PBPKO_00230 |
| CL_menses                       | Plasma menstrual loss                                                              | L/d             | *not specified*                            |
| PMR_PTL                         | plasma to proximal tubule lumen albumin ratio                                      | dimensionless   | *not specified*                            |
| PMR_L_ec                        | plasma to liver albumin ratio                                                      | dimensionless   | *not specified*                            |
| PMR_PT_ec                       | plasma to liver albumin ratio                                                      | dimensionless   | *not specified*                            |
| QTubule                         | proximaltubule fluid flow                                                          | L/d             | *not specified*                            |
| QUrine                          | Urine secretion flow                                                               | L/d             | *not specified*                            |
| fu_PTL                          | fraction unbound in proximal tubule lumen                                          | dimensionless   | *not specified*                            |
| fu_L_ec                         | fraction unbound in liver extracellular space                                      | dimensionless   | *not specified*                            |
| fu_PT_ec                        | fraction unbound in proximal tubule extracellular space                            | dimensionless   | *not specified*                            |
| SA_SIc                          | Intestinal surface area per kg body weight                                         | *not specified* | *not specified*                            |
| SA_SI                           | Intestinal surface area                                                            | cm^2            | *not specified*                            |
| Papp_SI                         | Intestinal apparent permeability                                                   | cm/d            | *not specified*                            |
| CL_I_passive                    | Intestinal passive transport clearance                                             | L/d             | *not specified*                            |
| CL_OATP2B1_Ic                   | Intestinal OATP2B1 transport clearance per kg tissue                               | L/d/kg          | *not specified*                            |
| CL_OATP2B1_I                    | Intestinal OATP2B1 transport clearance                                             | L/d             | *not specified*                            |
| CL_I                            | Intestinal net uptake clearance                                                    | L/d             | *not specified*                            |
| CL_OATP1B1c                     | Liver OATP1B1 transport clearance per kg tissue                                    | L/d/kg          | *not specified*                            |
| CL_OATP1B1                      | Liver OATP1B1 transport clearance                                                  | L/d             | *not specified*                            |
| CL_OATP1B3c                     | Liver OATP1B3 transport clearance per kg tissue                                    | L/d/kg          | *not specified*                            |
| CL_OATP1B3                      | Liver OATP1B3 transport clearance                                                  | L/d             | *not specified*                            |
| CL_OATP2B1_Lc                   | Liver OATP2B1 transport clearance per kg tissue                                    | L/d/kg          | *not specified*                            |
| CL_OATP2B1_L                    | Liver OATP2B1 transport clearance                                                  | L/d             | *not specified*                            |
| CL_NTCPc                        | Liver NTCP transport clearance per kg tissue                                       | L/d/kg          | *not specified*                            |
| CL_NTCP                         | Liver NTCP transport clearance                                                     | L/d             | *not specified*                            |
| CL_BSEPc                        | Liver BSEP excretion clearance per kg tissue                                       | L/d/kg          | *not specified*                            |
| CL_excretion_L                  | Liver BSEP excretion clearance                                                     | L/d             | *not specified*                            |
| CL_L                            | Net liver transport clearance                                                      | L/d             | *not specified*                            |
| CL_OAT3c                        | Kidney OAT3 transport clearance per kg tissue                                      | L/d/kg          | *not specified*                            |
| CL_OAT3                         | Kidney OAT3 transport clearance                                                    | L/d             | *not specified*                            |
| CL_OAT1c                        | Kidney OAT1 transport clearance per kg tissue                                      | L/d/kg          | *not specified*                            |
| CL_OAT1                         | Kidney OAT1 transport clearance                                                    | L/d             | *not specified*                            |
| CL_OAT4c                        | Kidney OAT4 transport clearance per kg tissue                                      | L/d/kg          | *not specified*                            |
| CL_OAT4                         | Kidney OAT4 transport clearance                                                    | L/d             | *not specified*                            |
| CL_reabsorption                 | Net kidney reabsorption clearance limited to nonnegative values                    | L/d             | *not specified*                            |

