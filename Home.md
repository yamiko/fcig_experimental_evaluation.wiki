#Basics

This wiki page covers some of the features of FCIG, a DSL for modelling fine-grained computer-interpretable guidelines (CIGs).

## Sample CIG in FCIG
    * Patient not on ART */	
    Condition not_on_ART:
        'On ART' is No
	
    /* Positive rapid HIV test result */
    Condition positive_rapid_HIV_test:
	    'HIV rapid test result' is positive
		
    /* Minimum age of children and adults */	
    Condition child_from_5_years:
	    age >= 5 years

    /* CD4 count threshold for adults */	
    Condition adult_CD4_count_threshold:
	    'CD4 count' <= 350 'cells/mm3'	

    /* Asymptomatic to mild HIV clinical stage */	
    Condition asymptomatic_to_mild_HIV:
	    'WHO clinical stage' is 'WHO stage 1/2'	

    /* Advanced to severe HIV clinical stage */	
    Condition advanced_to_severe_HIV:
	    'WHO clinical stage' is 'WHO stage 3/4'	

    /* Flag as eligible for ART */
    Action flag_eligible_for_ART:
      "Flag patient for" "ART"

    /* Recommendation for determining ART eligibility in children and adults agerd 5 and above with 
     * asymptomatic to mild HIV disease
     */
    Recommendation ART_eligibility_in_patients_from_5_years_with_mild_HIV:
	    Conditions not_on_ART, child_from_5_years, positive_rapid_HIV_test, 
		    adult_CD4_count_threshold, asymptomatic_to_mild_HIV
	    Actions flag_eligible_for_ART			
	
    /* Recommendation for determining ART eligibility in children and adults aged 5 years and above
     * with advanced to severe HIV disease
     */
    Recommendation ART_eligibility_in_patients_from_5_years_with_severe_HIV:
	    Conditions not_on_ART, positive_rapid_HIV_test, advanced_to_severe_HIV,
     		child_from_5_years 
	    Actions flag_eligible_for_ART			
	

