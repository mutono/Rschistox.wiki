# Introduction

This is a package for modelling schistosomiasis treatment in low to high prevalence settings. 
The model can be used for both *S.haematobium* and *S. mansoni*, and also for treatment of:
- Pre school aged children (pre-SAC)
- School aged children (SAC)
- Adult population

The package is developed from the Julia package Schistoxpkg (https://github.com/mattg3004/Schistoxpkg.jl) developed by Matt Graham.

The model allows the user to specify the proportion of population receiving treatment of praziquantel to the three groups mentioned above, and the efficacy of the treatment.
It is also modelled to accomodate vaccination, once available for use.

To install the package you need to have devtools installed. If this isn't installed, then install it with:
```R
> install.packages("devtools")
```
After this, you can run the following to install the package:
```R
> library(devtools) 
> devtools::install_github('mutono/Rschistox', build_vignettes=T)
```

Introduction
The Rschistox package uses a stochastic individual based model to simulate the cycle of the disease from the environment to the human body and back, as shown in the graphic below, as also seen in this publication: https://doi.org/10.1016/j.idm.2021.01.010


![https://doi.org/10.1016/j.idm.2021.01.010](https://user-images.githubusercontent.com/1639913/223716763-1cf2af7a-9524-4838-a902-d279cdcf4030.png)

# Model parameters

These are defined in the Parameters function and they include:

|Parameter|Definition|Value||
|:---------------|:-----------------------------|:-------------------|:-------------------|
|N| Human population size|500|
|time_step| length of time step (in days)|20|
|N_communities| number of communities in the population sharing the same environmental source|1|
|community_probs| probability of being in each community|1|
|community_contact_rate| contact rate with the environment for each of the community|1|
|density_dependent_fecundity| decrease in egg production per worm due to high density of worms|0.0007 for *S.mansoni* and 0.0006 for *S.haematobium*|
|average_worm_lifespan| average expectancy of a worm|2.7 - 10.5 for *S.mansoni* and 3 to 5 for *S.haematobium*|
|max_age| maximum age of individual|100|
|initial_worms| initial no. of worms|10|
|initial_miracidia|  initial no. of miracidia in the environment|1e+08|
|initial_miracidia_days| no.of days miracidia will age into cercariae larvae|1|
|init_env_cercariae| initial no of cercaria in the environment|1e+08|
|worm_stages| number of stages in the worm. Having 1 stage will result to a Gamma distribution|1|
|contact_rate| global contact rate for the uptake of larvae from the environment|Varies according to study population: 0.03 - 0.18|
|max_fec_contact_rate_product| product of max fecundity and the contact rate in the population. Setting this to a desired value is often a good way to ensure that the epidemic stays within a reasonable range, as when the max fecundity increases, if the contact rate doesn't decrease appropriately, then the behaviour of the outbreak can be unrealistically difficult to control.|
|max_fecundity| expected no. of eggs from a single worm|0.05 - 0.34 eggs/ worm pair for *S.mansoni* and 3 to 5.2 eggs/worm/10ml specimen in *S.haematobium*|
|age_contact_rates| contact rate for the uptake of larvae from the environment for the chosen age groups|[0.004484305, 0.538116592, 0.448430493, 0.008968610]|
|ages_for_contacts|  age groups for specifying contact rates|
|contact_rate_by_age_array|array holding contact rate for each age|
|mda_adherence| proportion of people who adhere to the MDA|
|mda_access| proportion of people who have access to the MDA|
|female_factor| factor for altering the contact rate for females, if we choose to have gender-specific behaviour which affects contact rate|
|male_factor| factor for altering the contact rate for males, if we choose to have gender-specific behavior which affects contact rate|
|miracidia_maturity | no of days after which miracidia will mature to cercariae|
|birth_rate| rate of birth of humans|
|human_cercariae_prop| proportion of cercariae which are able to infect humans|
|predis_aggregation| aggregation parameter for Poisson distributed egg production|0.04 - 0.24|
|cercariae_survival| proportion of cercariae that survive from one time point to the next|
|miracidia_survival| proportion of miracidia that survive from one time point to the next|
|death_prob_by_age| probability of dying each year, specified by age|
|ages_for_death| age ranges for death probabilities|
|r| aggregation parameter for negative binomially distributed egg production|0 - 0.1|
|vaccine_effectiveness| efficacy of a vaccine if one is used|0.86|
|drug_effectiveness | efficacy of a drug given during MDA|0.86|
|spec_ages| number of individuals by age group|
|ages_per_index| how many different ages we include in the spec_ages parameter|
|record_frequency| how often we should record the prevalence in the population during simulation|1/24|
|use_kato_katz| egg count |if 1, use Kato-Katz for egg count, if 0, do not use Kato Katz|
|kato_katz_par| parameter for Gamma distribution if KK is used|0.87|
|heavy_burden_threshold| number of eggs at which an individual is said to have a heavy infection|50|
|rate_acquired_immunity| rate at which immunity will be acquired for individuals. This will be multiplied by the cumulative number of worms people have had during their life to decide the level of immunity acquired|0|
|M0| if a particular formula of egg production is used, this parameter is required and is a proxy for mean worm burden|20|
|human_larvae_maturity_time| length of time (in days) after which a cercariae uptake by a human will mature into a worm|
|egg_sample_size| the proportion of eggs which are sampled from each individual every time we check their burden (between 0 and 1)| 1= all eggs in the person are sampled. Typical value for a urine sample may be ~1/100|
|input_ages| input ages for constructing contact array|
|input_contact_rates| input contact rates|[0.01, 1.2, 1, 0.02]|
|scenario| baseline prevalence scenario| can be one of "low adult", "moderate adult" or "high adult"|

# Model functions

- **Human()**: Information about a human individual (age, the pre determined age of death, community they are in, their gender, predisposition to picking up cercariae, the number of larvae, female and male worms and eggs in the individual along with a count of total lifetime eggs. Also it has their age dependent contact rate, adherence and access to interventions).

- **Parameters()**: It takes in all the parameters for the model
- **out()**: Has the different outputs we are interested in recording. This is the overall population burden, with categories for low, moderate and heavy burdens, along with separate categories for the school age children and adults. Along with these, the time of each result is recorded, so we can subsequently see the prevalence of the outbreak over time.
- **mda_information()**: Has the information on mda coverage, minimum and maximum age targeted, gender, drug efficacy and the time for the mda to be done.
- **vaccine_information()**: The information for the vaccine: coverage, minimum and maximum age targeted, gender, drug efficacy and the time for the vaccine to be done along with how long the vaccine provides protection for.
- **create_contact_settings()**: Create age dependent contact rates based on the scenario for input simulation which is either "low adult", "moderate adult" or "high adult".
- **make_age_contact_rate_array()**: It creates the contact rate array for each age of individual in the population, based either on a scenario basis ("low adult", "moderate adult" or "high adult"), through the create_contact_settings function, or through specifying an array of age breaks and the desired contact rates for the ages specified by the ages, using the input_ages and input_contact_rates variables.
- **get_death_age()**:  This creates the initial human population with randomly chosen age, and gender. Predisposition is taken to be gamma distributed
- **generate_ages_and_deaths()**: Step forward the population by a number of steps, where they go through aging and removing individuals when they pass their age of death. This generates an age distribution in the population which corresponds to the death_prob_by_age and ages_for_deaths parameters, which specify the probability of dying at each age.
- **create_population()**: create the initial human population with randomly chosen age, and gender.
- **create_population_specified_ages()**:Create the initial human population with an age distribution specified by the spec_ages variable
- **update_contact_rate()**: update the contact rate of individuals in the population
- **cercariae_uptake()**: uptake cercariae into humans, whilst updating cercariae with miracidia.
- **cercariae_uptake_with_human_larvae()**: uptake cercariae into humans, whilst updating cercariae with matured miracidia.
- **enact_maturity_function_false()** if false
- **enact_maturity_function_true()** if true
- **human_larvae_maturity()**: mature the human larvae into worms after a chosen number of days
- **miracidia_death()**: Kill a chosen proportion of miracidia in the environment
- **cercariae_death()**: Kill a chosen proportion of cercariae in the environment
- **worm_maturity()**: Kill worms within human host
- **calculate_worm_pairs()**: calculate how many pairs of worms there are in each human host
- **egg_production()**: produce eggs for individuals, dependent on how many worms they have and the max fecundity and density dependent fecundity of the population
- **egg_production_increasing()**: produce eggs for individuals, dependent on how many worms they have and the max fecundity and density dependent fecundity of the population
- **miracidia_production()**: release eggs from individuals into the environment as miracidia. Release is relative to the contact rate with the environment for each individual.
- **death_of_human()**: Death of humans
- **birth_of_human()**: Birth of humans
- **administer_drug()**: administer mda drugs to chosen individuals in the population
- **administer_vaccine()**:administer vaccine to chosen individuals in the population
- **mda()**: administer mda in the population
- **update_mda()**: update when the next mda will take place
- **create_mda()**: create a set of mda's which will be performed regularly
- **vac_decay()**: decrease vaccination status for each person by 1 each day
- **kato_katz()**: calculate number of eggs using kato katz method
- **count_eggs()**: count the total number of eggs in the human population
- **get_prevalences()**: calculate the desired prevalences in the human population
- **save_population_to_file()**: save the environment variables in a specified file
- **load_population_from_file()**: load the environmental variables saved in the specified file
- **generate_age_distribution()**: generate a distribution for ages based on a specified demography
- **specified_age_distribution()**: construct the set of ages, with size N
- **update_env_to_equilibrium()**:  update the population for a given length of time
- **update_env_to_equilibrium_human_larvae()**: update the population for a given length of time
- **update_env_to_equilibrium_increasing()**:update the population for a given length of time. Larvae are uptaken from the environment immediately to worms and eggs are produced using a monotonically increasing function
- **update_env_constant_population()**: update the population for a given length of time. Here we include deaths and for each death an individual is immediately born. Interventions are included and larvae are immediately uptaken as worms
- **update_env_constant_population_human_larvae()**: Interventions are included and larvae are uptaken as larvae in the humans.
- **update_env_constant_population_increasing()**: Interventions are included and larvae are uptaken immediately as worms and egg production follows a monotonically increasing function
- **update_env_no_births_deaths()**: Interventions are included and larvae are uptaken immediately as worms
- **update_env_no_births_deaths_human_larvae()**: Interventions are included and larvae are uptaken as larvae in humans
- **update_env_no_births_deaths_increasing()**: Interventions are included and larvae are uptaken as immediately as worms and egg production is monotonically increasing
- **collect_prevs()**: collect multiple prevalences within the population and store in appropriate arrays
- **run_repeated_sims_no_population_change_human_larvae()**: run multiple simulations where the population is aged, but each death is replaced by a birth and larvae are uptaken by humans as larvae
- **run_repeated_sims_no_population_change_increasing()**: run multiple simulations where aging of the population is not included, larvae are uptaken by humans as worms
- **run_repeated_sims_no_births_deaths()**: run multiple simulations where aging of the population is not included and larvae are uptaken by humans as worms
- **run_repeated_sims_no_births_deaths_human_larvae()**: run multiple simulations where aging of the population is not included and larvae are uptaken by humans as larvae
- **run_repeated_sims_no_births_deaths_increasing()**: run multiple simulations where aging of the population is not included and larvae are uptaken by humans as worms, and egg production is monotonically increasing






