===========================
Import modules
---------------------------

===========================
Known Constants
---------------------------
hydrogen mass,
helium mass,
speed of light,
gravitational constant,
Boltzmann's constant,
radiation constant,

===========================
Model Parameters
---------------------------
gamma,
mean molecular mass,
initial temperature,

===========================
Auxiliary Functions 
---------------------------

Jeans radius(M),
speed of sound in gas(T),
area of shell(r,T) # outer radius,
volume of shell(r,T),
radiation pressure(T),
gas pressure(m,r,T),
mass internal of radius(r),
gravity pressure(r),
gravitational potential(r),

============================
Main Problem
----------------------------

steps:
1) Make an array 'M_clouds' of model cloud masses that can be compared with known results.
Make an array 'df_clouds' of dataframe names
Make an array of 'textbook_T' with textbook times

2) Make main function 'cloud_collapse(M, T_textbook, **N_time, **N_shells, **tol_time, **tol_shell)
M = cloud mass
T = textbook time for cloud to collapse
N_time = number of time slices
N_shells = number of shells
tol_time = relative time tolerance between textbook and model
tol_shell = termination tolerance for hydrostatic equilibrium 

3) make a time array from 0 to t_max with increments of delta t. t_max = (textbook time) x (1 + tolerance time). delta_t = t_max/N_time

4) calculate initial cloud radius

5) calculate initial sound speed in gas

6) make radius array for cloud that is sufficiently small compared to initial sound speed

7) break up the cloud into 'N_shells' shells with width = (sound speed) x (delta t). Assign the shell boundaries to the nearest index in cloud radius array

8) create panda data frame with empty arrays:
['element'], (dimension)
['pos'], (N_time,N_shell) # cloud radius of inner shell boundary
['sound'], (N_time,N_shell) # sound speed in shell
['gas'], (N_time,N_shell) # gas pressure of shell
['rad'], (N_time,N_shell) # radiation pressure of shell
['grav'], (N_time,N_shell) # gravity pressure on shell
['U'], (N_time,N_shell) # gravity potential of shell
['delta_U'], (N_time,N_shell) # change in gravity potential from previous step
['mfp'], (N_time,N_shell) # mean free path of shell
['T'], (N_time,N_shell) # shell temperature

9) make for loop and fill in dataframe. Breaking conditions are:
9.1)if inner shell temperatures reach 10^7 K -> cloud can undergo nuclear fusion -> main sequence star
9.2)if maximum change of all shells is less then some tolerance -> cloud has reached hydrostatic equilibrium without turning into a main sequence star.

10) if data frame terminates early, note the completion time. If it does not terminate early, specify that tolerances may need to be adjusted and/or model refined.

11) have function 'cloud_collapse' return data frame and save dataFrame to a 'df' folder.

12) make function 'plot_collapse(df_clouds)

13) make function 'plot_axis(df,i) inside 'plot_collapse' that calls a single dataframe to plot Temp vs time of inner shell(s), were "i" is an index used for axis subplot. if dataframe does not exist, call 'cloud_collapse(M_clouds[i], textbook_T[i]).

14 ) make function 'cloud_movie(df)' that will make an animated movie of the luminosity.








