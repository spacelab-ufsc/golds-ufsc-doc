.. budgets.rst

    Copyright The GOLDS-UFSC Contributors.

    GOLDS-UFSC Documentation

    This work is licensed under the Creative Commons Attribution-ShareAlike 4.0
    International License. To view a copy of this license,
    visit http://creativecommons.org/licenses/by-sa/4.0/.

.. _ch:budgets:

**************************************
Technical Budgets and Mission Analysis
**************************************

This chapter presents a general analysis of the mission, such as a preliminary analysis of the satellite's estimated orbit, estimated lifetime, and the amount of data exchanged along its operation.

Another type of analysis presented is the satellite budgets, such as the power and link budgets.

Requirements
============

The mission requirements are listed next:

#. The power system must be able to harvest solar energy.
#. The power system must be able to store energy for use when GOLDS-UFSC is eclipsed.
#. The power system must supply energy to all other modules.
#. The data handling system must communicate with the other modules and store their data.
#. The communications system must send a beacon signal periodically using VHF radio.
#. The communications system must send the CubeSat telemetry using UHF radio.
#. The communications system must be able to receive telecommands and respond to them accordingly.
#. The attitude system must be able to perform a 1-axis stabilization of the CubeSat.
#. GOLDS-UFSC must be able to receive and execute a shutdown telecommand, therefore ceasing all transmissions.
#. The downlink transmissions must be done once at a time, either telemetry or beacon.
#. The ground station must operate under the proper radio frequency communication licenses.
#. GOLDS-UFSC must comply with international and Brazilian radio license agreements and restrictions.
#. The team must build and operate a ground station for full communication with GOLDS-UFSC.
#. GOLDS-UFSC must be capable of sustaining the primary payload (EDC) operation.
#. The service module and payload must employ materials and components that do not compromise or damage LIT/INPE test facilities.
#. The satellite must reenter the Earth's atmosphere within 25 years.
#. It is recommended that the satellite be placed in an orbit up to 500 km.

Mission Analysis
================

Reference Orbit
---------------

:numref:`tab:orbit-parameters` gives the mission inputs for the next simulation in the General Mission Analysis Tool (GMAT) :cite:`gmat`.

.. _tab:orbit-parameters:

.. list-table:: GOLDS-UFSC reference orbit and launch date.
   :header-rows: 1
   :align: center

   * - Parameter
     - Mission input
   * - Orbit type
     - Sun-synchronous (near-polar, retrograde)
   * - Nominal altitude
     - 550 km
   * - Nominal inclination
     - 97.593° (first-order estimate)
   * - Local time of the descending node (LTDN)
     - 13:30 mean local solar time
   * - Planned launch date
     - 13 March 2027

The nominal altitude is 50 km above the recommendation in the mission requirements. The lifetime analysis will assess the separate requirement for atmospheric reentry within 25 years.

Orbit Propagation
-----------------

A simulation script was developed for the General Mission Analysis Tool (GMAT)
to propagate the spacecraft from an initial position and velocity and record its
altitude over time. The launch is planned from China. The epoch and orbital
phase in the table are assumptions for the analysis pending the launch
provider's separation state. The target LTDN of 13:30 will be checked at
southbound equator crossings.

.. csv-table:: Initial orbit and spacecraft properties
   :header: "Parameter", "Adopted value"
   :align: center

   Initial epoch, 13 March 2027 at 12:00:00 UTC
   Earth-centered reference frame, EarthMJ2000Eq
   Semimajor axis, 6928.137 km
   Eccentricity, 0.001
   Inclination, 97.593°
   Right ascension of the ascending node, 193.396°
   Argument of perigee, 360° (equivalent to 0°)
   True anomaly, 180°
   Dry mass, 2.2 kg
   Effective drag area, 0.01 m²
   Drag coefficient, 2.2
   Solar radiation pressure area, 0.02 m²
   Reflectivity coefficient, 1.8

GMAT evaluated Earth's gravitational acceleration with the EGM96 gravity field
and atmospheric density with NRLMSISE-00. In the spherical drag model, the
density, velocity relative to the atmosphere, drag coefficient and area-to-mass
ratio determine how rapidly the spacecraft loses orbital energy. The
Runge–Kutta integrator adjusts its internal step to meet the requested accuracy.
A daily report can therefore summarize a trajectory computed with many shorter
steps and still record a threshold crossing between two reporting dates.

.. csv-table:: Propagation settings for the preliminary daily run and the planned campaign
   :header: "Parameter", "Preliminary daily run", "Planned campaign"
   :align: center

   Earth gravity, EGM96 (4 × 4), EGM96 (4 × 4)
   Atmospheric density and drag, NRLMSISE-00 and spherical drag, Same
   Solar and lunar point-mass gravity, Omitted, Enabled
   Solar radiation pressure, Off, On
   Predicted space weather, Schatten nominal intensity and timing, Varies by group
   Integrator, RungeKutta89, RungeKutta89
   Initial integration step, 600 s, 300 s
   Minimum / maximum step, 0.001 s / 2700 s, Same
   Maximum step attempts, 50, 50
   Stop on accuracy violation, Yes, Yes
   Integrator accuracy, 1e-7, Selected in Group A
   Output sampling, Daily and at termination, Daily and at termination
   End of propagation, 200 km altitude, 200 km altitude or 25 years

.. _fig:fsat2-gmat:

.. admonition:: Figure pending GMAT simulation

   Three-dimensional view of the reference orbit around Earth.

.. _fig:fsat2-gmat-groundtrack:

.. admonition:: Figure pending GMAT simulation

   Ground track with the descending equator crossing marked and its local solar time indicated.

Orbital Lifetime
----------------

The planned campaign compares the elapsed time from the same initial orbit to
the first crossing of 200 km. Group A uses six runs under identical space
weather conditions to select an integrator tolerance. With that tolerance
fixed, Group B tests 15 combinations of constant solar flux and geomagnetic
activity. Group C tests nine time-varying forecasts spanning three solar cycle
intensities and three cycle timings. These 30 cases require 29 distinct runs
if B08 reuses the Group A run with identical settings. Additional convergence
checks are counted separately.

Preliminary decay results
^^^^^^^^^^^^^^^^^^^^^^^^^

The daily run started at an altitude of 556.93 km. The nominal 550 km describes
the reference orbit, while the report gives the instantaneous altitude at the
chosen orbital phase. At day 7850 the spacecraft was still at 221.87 km. GMAT
recorded the 200 km crossing at **7850.60 days (21.49 years)**. The final
fraction of a day matters when comparing integrator settings. The run used
Schatten forecasts and the preliminary force model in the propagation table.
Group A requires constant weather and additional perturbations, so its
convergence test still awaits comparable runs.

A separate, more densely sampled GMAT report also starts at 556.93 km and
reaches 200 km after **3383.16 days (9.26 years)**. Python and NumPy read the
elapsed time and altitude from the report, and Matplotlib plots each altitude
against its timestamp. The report contains only these two quantities. Its
force model and weather inputs cannot be established from the recorded
columns, so the difference between the two crossing times cannot be
attributed to any one parameter.

.. figure:: curves/golds-ufsc-decay.*
   :align: center
   :alt: Preliminary altitude history ending at 200 km after about 3383 days.

   Preliminary altitude history from the densely sampled report.

Both runs end at an operational threshold of 200 km. Assessing the mission's
25-year atmospheric reentry requirement also requires accounting for the
remaining descent. In the planned campaign, propagation stops at the first
200 km crossing or after 9131.25 days (25 years of 365.25 days each).

Group A — Numerical convergence
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group A isolates numerical error by keeping the physical environment the same
in every run. Both weather sources use ``ConstantFluxAndGeoMag``. The daily
solar radio flux (F107) and its averaged value (F107A) are fixed at 150 solar
flux units (SFU), and the geomagnetic activity index Kp is fixed at 3.
Only the integrator's ``Accuracy`` varies.

.. csv-table:: Group A cases
   :header: "A01 (reference)", "A02", "A03", "A04", "A05", "A06"
   :align: center

   1e-11, 1e-10, 1e-9, 1e-8, 1e-7, 1e-6

Record wall-clock runtime and elapsed orbital time for each case. For cases that
reach 200 km, compare the crossing time against A01 using
:math:`100 |T_i - T_{A01}| / T_{A01}` percent. Confirm convergence of A01,
tightening the tolerance and reducing the maximum step if needed. Select the
fastest configuration with a relative error below 0.1%. Compare altitude
histories for cases that reach the time limit. Repeat B01 at the reference
precision to check the selected tolerance under low solar activity.

.. admonition:: Group A results and plots pending

   Report runtime, termination condition, time to 200 km and relative error by
   case. Identify the selected accuracy and its reference check. Plot relative
   error and runtime against integrator accuracy.

Group B — Constant space weather
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group B measures sensitivity to sustained solar and geomagnetic activity at
the accuracy selected in Group A. Each row sets
F107 and F107A to the same value. Columns vary Kp independently.

.. csv-table:: Group B case identifiers
   :header: "F107 = F107A (SFU)", "Kp = 1", "Kp = 3", "Kp = 5"
   :align: center

   70,  B01, B02, B03
   100, B04, B05, B06
   150, B07, B08, B09
   200, B10, B11, B12
   250, B13, B14, B15

Reuse the selected Group A run for B08 only if all settings match. B01 and B15
are candidates for the longest and shortest times to 200 km, respectively.
Determine the extremes from the completed runs.

.. admonition:: Group B results and plots pending

   Report the time to 200 km or censoring status for each case. Plot time to
   200 km versus F107 with one curve per Kp and a heat map over F107 and Kp.
   Mark cases that reach the time limit.

Group C — Schatten forecasts
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group C introduces time-varying weather at the accuracy selected in Group A.
CSSI supplies historical indices and Schatten supplies forecasts. The nine
combinations vary the intensity of the solar cycle (rows) and when it occurs
(columns).

.. csv-table:: Group C case identifiers
   :header: "Intensity", "EarlyCycle", "NominalCycle", "LateCycle"
   :align: center

   MinusTwoSigma, C01, C02, C03
   Nominal,       C04, C05, C06
   PlusTwoSigma,  C07, C08, C09

C05 is the nominal forecast. Compare all nine cases to identify which cycle
intensity and timing produce the longest observed time to 200 km.

.. _fig:lifetime-analysis:

.. admonition:: Group C results and plots pending

   Compare termination times and status for the nine forecasts. Plot altitude
   versus elapsed time with the 200 km threshold, the C05 trajectory and the
   minimum-to-maximum altitude envelope across available trajectories.

Execution records and interpretation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Verify parameter names and weather file syntax, availability, version and date
coverage in the installed GMAT release. Record coverage gaps explicitly before
using a forecast. Keep a separate script, output file and log for each run,
using unique paths for parallel runs. Record the GMAT version, complete
configuration, weather filenames and publication dates, file hashes when
available, runtime and completion status.

Use explicit GMAT reports or an equivalent validated output mechanism. Record
the initial state, one sample every 86400 s and the exact final state, including
a final partial day. Use accumulated absolute epoch targets and keep both stop
conditions active throughout each segment. Integration remains adaptive between
output samples.

.. csv-table:: Time series fields and units
   :header: "Fields", "Units"
   :align: center

   "ElapsedDays, A1ModJulian", days
   UTCGregorian, UTC date and time
   "Earth.Altitude, Earth.SMA", km
   Earth.ECC, dimensionless
   "Earth.INC, Earth.RAAN, Earth.AOP", degrees
   "Earth.RadPer, Earth.RadApo", km from Earth's center

Export one summary CSV row per case with the following fields (shown on
multiple lines for readability):

.. code-block:: text

   simulation_id, weather_source, accuracy, f107, f107a, kp,
   schatten_error_model, schatten_timing_model, initial_epoch, final_epoch,
   elapsed_days, orbital_lifetime_days, orbital_lifetime_years,
   execution_time_s, termination_condition, status

Compute elapsed time from the difference between epochs on a common time scale.
Populate the lifetime fields for successful 200 km crossings. At the 25-year
limit, retain the observed duration, mark the case as right-censored and leave
the exact lifetime fields empty. Record numerical failures separately and leave
inapplicable fields empty.

The constant-weather cases measure sensitivity to prescribed conditions. They
vary F107 and F107A together, so their individual effects cannot be inferred.
The campaign holds the atmospheric model, spacecraft properties, initial orbit
and launch epoch fixed. The case matrix has no assigned probabilities, and the
Schatten ±2 sigma inputs do not define a confidence interval for orbital lifetime.

.. admonition:: Campaign summary pending validation

   Report minimum, nominal (C05) and maximum observed times to 200 km with case
   identifiers, noting censored cases that leave an extreme undetermined.
   Compare the findings with the 25-year reentry requirement and identify any
   additional evidence needed for the descent below 200 km.

Ground Station Access and Data Transfer
---------------------------------------

The access analysis will cover the first 60 days after insertion. A pass starts when the spacecraft rises above 15° elevation and ends when it drops below 15° as seen from the station. The two stations are:

* SpaceLab, Florianópolis (27° 36' 00.9" S, 48° 31' 03.2" W).
* INPE/CRN, Natal (5° 50' 10.1" S, 35° 12' 27.5" W).

.. admonition:: Plot pending GMAT simulation

   Contact windows versus elapsed time, with one row per station.

For each station, the analysis will report the pass count, minimum, mean and maximum pass durations, and total contact time. For a single spacecraft downlink, overlapping windows count once toward the combined contact time. Multiplying that time in seconds by the downlink bit rate gives the theoretical raw data volume in bits, before protocol overhead and operating losses.

.. _mass-budget:

Mass Budget
===========

The mass budget of the satellite can be seen in :numref:`tab:mass-budget`.

.. _tab:mass-budget:

.. list-table:: Mass budget of the satellite.
   :header-rows: 1
   :align: center

   * - **Subsystem**
     - **Model**
     - **Mass [g]**
   * - OBDH
     - SpaceLab OBDH 2.0
     - 53
   * - TTC
     - SpaceLab TTC 2.0
     - 52
   * - EPS
     - SpaceLab EPS 2.0
     - 80
   * - Battery
     - SpaceLab Battery Module 4C
     - 235
   * - Antenna
     - ISISpace AntS
     - 89
   * - ACS
     - SpaceLab Passive ACS 2U
     - 100 (TBC)
   * - Payload
     - INPE-RN EDC
     - 75 (×2)
   * - Radiation instrument
     - SpaceLab Payload X
     - 75 (TBC)
   * - Interface
     - SpaceLab Interface Boards
     - 40
   * - PC-104 Adapter
     - SpaceLab PC-104 Adapter
     - 50 (TBC)
   * - Solar Panel
     - Orbital Custom Solar Panel
     - 266
   * - Shields
     - 3 mm aluminum sheets
     - 590 (TBC)
   * - Structure
     - Usiped Custom 2U Structure
     - 206
   * - Cables
     - -
     - 200
   * - Others
     - -
     - 100
   * - Total
     - -
     - **2211**
   * - Max. CubeSat 2U
     - -
     - 2666
   * - Margin
     - -
     - 455

According to the CubeSat standard :cite:`cds`, the maximum mass of each unit must be 1.33 kg. As the GOLDS-UFSC is a 2U CubeSat, the maximum allowed mass of the project is 2.66 kg. Considering the weight of each subsystem presented in :numref:`tab:mass-budget`, the current total mass of the object is below the maximum allowed, with a margin of 16 %.

.. _power-budget:

Power Budget
============

According to section 10.3 of :cite:`larson2005`, the power budget of a satellite can be determined through three steps:

#. Prepare operating power budget
#. Size the battery
#. Estimate power degradation over mission life

Input Power
-----------

The figures and estimates in this power budget use the previous illumination scenarios. Updating the power margin and battery sizing for the reference orbit requires sunlight and eclipse durations from the new GMAT run.

Simulations of the energy input to the solar panels along some orbits can be seen in the :numref:`fig:sp_sim_power` graph. Two extreme orbit scenarios, without and with maximum eclipse, were tested. The figures show the power generated on each side of the CubeSat, as well the total and average values.

.. _fig:sp_sim_power:

.. figure:: curves/sp_sim_power.*
   :width: 90%
   :align: center
   :alt: Simulated input power of the solar panels.

   Simulated input power of the solar panels.

.. _fig:max_eclipse:

.. figure:: curves/GOLDS_com_eclipse.*
   :width: 45%
   :align: center
   :alt: Maximum eclipse.

   Maximum eclipse.

.. _fig:without_eclipse:

.. figure:: curves/GOLDS_sem_eclipse.*
   :width: 45%
   :align: center
   :alt: Without eclipse.

   Without eclipse.

From these simulations, the results in :numref:`tab:power-simulations` were obtained:

.. _tab:power-simulations:

.. list-table:: Results for the power input.
   :header-rows: 1
   :align: center

   * - **Parameter**
     - **Maximum eclipse**
     - **Without eclipse**
   * - Peak power
     - 12282.7 mW
     - 10217.2 mW
   * - Average power (total orbit)
     - 6306.9 mW
     - 8519.6 mW
   * - Average (sunlight)
     - 10048.9 mW
     - 8519.6 mW
   * - Orbit period
     - 5720 s
     - 5720 s
   * - Sun light period
     - 3590 s
     - 5720 s
   * - Eclipse period
     - 2130 s
     - 0 s

Operating Power Budget
----------------------

Typical operating voltages and current and power ranges consumed by each satellite subsystem are presented in :numref:`tab:power-requirements`.

.. _tab:power-requirements:

.. list-table:: Power requirements of the subsystems and payloads of the satellite.
   :header-rows: 1
   :align: center

   * - Module
     - Voltage [V]
     - Current min. [mA]
     - Current max. [mA]
     - Power min. [mW]
     - Power max. [mW]
   * - OBDH
     - 3.3
     - 35
     - 200
     - 115
     - 660
   * - TTC (µC)
     - 3.3
     - 40
     - 40
     - 132
     - 132
   * - TTC (radio module)
     - 5
     - 10
     - 650
     - 33
     - 3250
   * - EPS (digital part)
     - 7.4
     - 50
     - 260
     - 165
     - 858
   * - EPS (heater)
     - 7.4
     - 675
     - 675
     - 5000
     - 5000
   * - Antenna module
     - 3.3
     - 60
     - 550
     - 200
     - 1800
   * - Payload EDC
     - 5
     - 250
     - 250
     - 1250
     - 1250
   * - Radiation instrument
     - 5
     - TBD
     - TBD
     - TBD
     - TBD

Using the information presented in :numref:`tab:power-requirements`, and the activation periods defined for each module (the duty cycle), we arrive at the average satellite consumption present in :numref:`tab:power-consumption`.

.. _tab:power-consumption:

.. list-table:: Power consumption of the subsystems and payloads of the satellite.
   :header-rows: 1
   :align: center

   * - **Module**
     - **Duty Cycle [%]**
     - **Power [mW]**
   * - OBDH
     - 100
     - 115
   * - TTC (radio 1 RX)
     - 95
     - 65
   * - TTC (radio 1 TX)
     - 5
     - 3250
   * - TTC (radio 2 RX)
     - 95
     - 65
   * - TTC (radio 2 TX)
     - 5
     - 3250
   * - EPS
     - 100
     - 320
   * - BAT (idle)
     - 90
     - 0
   * - BAT (heater full)
     - 10
     - 5000
   * - Antenna (deployment)
     - 0
     - 1800
   * - Antenna (deployed)
     - 100
     - 35
   * - Payload EDC
     - 100
     - 1250
   * - Radiation instrument
     - 0
     - 1000
   * - Satellite
     - 
     - :math:`\cong` 2668

The duty cycles of :numref:`tab:power-consumption` were defined according to the following assumptions:

* One of the EDC payload is always off (cold redundancy).
* The Radiation instrument is turned on just during limited periods and only with telecommands.

As can be seen from :numref:`fig:sp_sim_power` and :numref:`tab:power-consumption`, there is a slight positive margin of **76.9 mW** in the power budget.

Battery Sizing
--------------

As described in :cite:`larson2005`, the battery sizing of a satellite can be made by following the steps below:

#. Estimate power level that the battery must supply
#. Compute discharge cycle duration, charge cycle duration, and numbers of charge-discharge cycles
#. Select depth of discharge
#. Select charge rate
#. Compute battery recharge power

The power level that the battery must supply is the total power consumption of the satellite and is available in :numref:`tab:power-consumption`.

The discharge and charge cycle duration can be obtained from :numref:`fig:sp_sim_power`. The discharge duration is approximately 35.3 min (or 0.5889 h), and the charge cycle duration is 61.83 min (or 1.031 h). This is considering a single complete orbit.

The depth of discharge (DoD (Depth of Discharge)) can be obtained using the :eq:`eq:dod-equation`.

.. math::
   :label: eq:dod-equation

   DoD = \frac{D_{i} \cdot D_{t}}{C} \cdot 100\ \%

Where:

* :math:`D_{i}`: Discharge rate
* :math:`D_{t}`: Discharge period
* :math:`C`: Battery capacity

As the battery cells are already selected (5000 mAh in total, as described in :ref:`ssec:battery-module`), the current DoD is computed in :eq:`eq:dod-value`.

.. math::
   :label: eq:dod-value

   DoD = \frac{2668\ mW \cdot 0.5889\ h}{18500\ mWh} \cdot 100 \cong \mathbf{8.5\ \%}

The charge rate can be estimated from the power input of the solar panels when the satellite is in sunlight. As presented before, the simulation results estimate the power input as 4315.6 mW. Considering the charge time as 61.83 min (or 1.031 h), the input energy is 4450 mWh. From :numref:`tab:power-consumption`, the power consumption of the satellite at sunlight is 2169 mW (or 2236 mWh considering the sunlight period). This way, energy input at sunlight is obtained in :eq:`eq:energy-input-sun-light`.

.. math::
   :label: eq:energy-input-sun-light

   4450 - 2236 = 2214\ mWh

From the DoD calculation, the energy consumption during the eclipse is 1571 mWh. This way, the energy margin of the battery becomes positive (:math:`2214 - 1571 = 643 mWh`), as expected from the power budget results.

All results from the battery sizing are available in :numref:`tab:battery-sizing-results`.

.. _tab:battery-sizing-results:

.. list-table:: Battery sizing results.
   :header-rows: 1
   :align: center

   * - **Parameter**
     - **Value**
     - **Unit**
   * - Battery capacity
     - 18500
     - mWh
   * - Energy consumption on sunlight
     - 2169
     - mWh
   * - Energy consumption on eclipse
     - 1571
     - mWh
   * - Sunlight duration
     - 1.031
     - h
   * - Eclipse duration
     - 0.5889
     - h
   * - Depth of Discharge (DoD)
     - 8.5
     - %
   * - Total battery energy margin
     - 643
     - mWh

From the results, the battery sizing is well suited for the current satellite configuration and the planned behavior.

Power Degradation Over Mission Life
-----------------------------------

Two major events along the satellite operation should be considered in the power degradation analysis:

#. Solar panels degradation
#. Battery degradation

From :cite:`larson2005`, 5 % per year is a usual number for the solar panels' degradation, in other words, the general efficiency of the solar panels decays at a rate of 5 % per year of operation.

Link Budget
===========

The link budget of all satellite radio links is available in :numref:`tab:link-budget-results`.

.. _tab:link-budget-results:

.. list-table:: Link budget results.
   :header-rows: 1
   :align: center

   * - **Variable**
     - **Beacon**
     - **Downlink**
     - **Uplink**
     - **Uplink (Payload)**
     - **Unit**
   * - Altitude
     - 550
     - 550
     - 550
     - 550
     - km
   * - Elevation
     - 0
     - 0
     - 0
     - 0
     - °
   * - Frequency
     - 146
     - 450
     - 450
     - 401.635
     - MHz
   * - Modulation
     - GMSK
     - GMSK
     - GMSK
     - BPSK
     - -
   * - Protocol
     - NGHam
     - NGHam
     - NGHam
     - SBCD
     - -
   * - Transmit power
     - 30
     - 30
     - 44
     - 30
     - dBm
   * - Transmitter antenna gain
     - 0
     - 0
     - 12
     - 3
     - dBi
   * - Receiver antenna gain
     - 12
     - 12
     - 0
     - 0
     - dBi
   * - FSPL
     - 144.4
     - 154.2
     - 154.2
     - 153.2
     - dB
   * - Power at receiver
     - -107.4
     - -117.2
     - -103.16
     - -125.2
     - dBm
   * - Receiver sensibility
     - -134
     - -134
     - -126
     - -128
     - dBm
   * - System losses
     - 5
     - 5
     - 5
     - 5
     - dB
   * - Receiver noise temp.
     - 361.7
     - 361.7
     - 361.7
     - 361.7
     - K
   * - Antenna noise temp.
     - 300
     - 300
     - 300
     - 300
     - K
   * - System noise temp.
     - 661.7
     - 661.7
     - 661.7
     - 661.7
     - K
   * - Data rate
     - 1200
     - 9600
     - 9600
     - 400
     - bps
   * - Received SNR
     - 32.22
     - 13.41
     - 27.41
     - 19.17
     - dB
   * - SNR required for :math:`10^{-5}` BER [#fec]_
     - 9.6
     - 9.6
     - 9.6
     - 9.6
     - dB
   * - Link margin
     - :math:`\geq` 22.62
     - :math:`\geq` 3.812
     - :math:`\geq` 17.81
     - :math:`\geq` 9.57
     - dB

.. [#fec] Without FEC (Forward Error Correction).

As can be seen, considering the worst case for the estimated orbit, that is, with the satellite on the horizon and with an elevation of zero degrees, the margin of all links is positive with a considerable balance.

All equations and steps used to obtain the results of :numref:`tab:link-budget-results` are available in :ref:`anx:link-budget`.
