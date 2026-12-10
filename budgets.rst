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

The proposed 550 km Sun-synchronous orbit sets the starting point for assessing
orbital lifetime and communications coverage. To inform the assessment of the
25-year reentry requirement, the simulations estimate how long GOLDS-UFSC takes
to descend to 200 km under different solar and geomagnetic conditions. A planned
access analysis will use contact times at Florianópolis and Natal to estimate
how much data the spacecraft can downlink during its first 60 days in orbit.

Reference Orbit
---------------

:numref:`tab:orbit-parameters` gives the mission inputs used in the General Mission Analysis Tool (GMAT) :cite:`gmat`.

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

The nominal altitude is 50 km above the recommendation in the mission requirements. The lifetime analysis below assesses the separate requirement for atmospheric reentry within 25 years.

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

.. csv-table:: Propagation settings for the preliminary daily run and the decay campaign
   :header: "Parameter", "Preliminary daily run", "Decay campaign"
   :align: center

   Earth gravity, EGM96 (4 × 4), EGM96 (4 × 4)
   Atmospheric density and drag, NRLMSISE-00 and spherical drag, Same
   Solar and lunar point-mass gravity, Omitted, No additional point masses specified
   Solar radiation pressure, Off, On
   Predicted space weather, Schatten nominal intensity and timing, Varies by group
   Integrator, RungeKutta89, RungeKutta89
   Initial integration step, 600 s, 600 s (300 s in A06)
   Minimum / maximum step, 0.001 s / 2700 s, Same
   Maximum step attempts, 50, 50
   Stop on accuracy violation, Yes, Yes
   Integrator accuracy, 1e-7, Varied in Group A (1e-9 in Groups B and C)
   Output sampling, Daily and at termination, Daily and at termination
   End of propagation, 200 km altitude, 200 km altitude or 25 simulated years (9125 days)

.. _fig:fsat2-gmat:

.. admonition:: Figure pending GMAT simulation

   Three-dimensional view of the reference orbit around Earth.

.. _fig:fsat2-gmat-groundtrack:

.. admonition:: Figure pending GMAT simulation

   Ground track with the descending equator crossing marked and its local solar time indicated.

Orbital Lifetime
----------------

All 30 campaign cases used the same initial orbit and spacecraft properties.
The campaign first tested how sensitive the predicted decay time was to
numerical accuracy, then examined how space weather affected atmospheric
density, drag and the rate of altitude loss.

* **Group A (6 cases)** compared integrator tolerances under fixed solar and
  geomagnetic conditions. The fastest setting that reproduced the reference
  crossing time to within 0.1% was used throughout Groups B and C.
* **Group B (15 cases)** paired five constant solar flux levels with three
  geomagnetic activity levels. Comparing cases at a common flux or a common
  geomagnetic index shows how decay responds to a sustained change in the
  other input.
* **Group C (9 cases)** used time-varying Schatten forecasts. Pairing three
  solar cycle intensities with three cycle timings tested how both the strength
  of solar activity and its timing relative to launch affect orbital decay.

To limit processing time, each campaign simulation was configured to stop when
the spacecraft first descended to 200 km altitude or when 25 years of simulated
time (9125 days) had elapsed, whichever came first. The tables report the time
to 200 km in whole days. An entry of **> 9125** indicates that the spacecraft
was still above 200 km at the time limit.

Preliminary decay results
^^^^^^^^^^^^^^^^^^^^^^^^^

The daily run started at an altitude of 556.93 km. The nominal 550 km describes
the reference orbit, while the report gives the instantaneous altitude at the
chosen orbital phase. At day 7850 the spacecraft was still at 221.87 km. GMAT
recorded the 200 km crossing at **7850.60 days (21.49 years)**. The final
fraction of a day matters when comparing integrator settings. The run used
Schatten forecasts and the preliminary force model in the propagation table.
Group A uses constant space weather for its convergence test.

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

Group A — Numerical convergence
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group A held the daily and averaged solar radio flux (F107 and F107A) at
150 solar flux units (SFU) and the geomagnetic activity index (Kp) at 3.
Relative differences use the reported crossing time for A01 as the reference.

.. csv-table:: Effect of integrator accuracy on the time to 200 km
   :header: "Case", "Accuracy", "Time to 200 km (days)", "Difference from A01 (%)", "Computing time (s)"
   :align: center

   A01, 1e-11, 3428, 0.000, 965
   A02, 1e-10, 3428, 0.000, 558
   A03, 1e-9, 3431, 0.088, 382
   A04, 1e-8, 3468, 1.167, 304
   A05, 1e-7, 4001, 16.715, 322
   A06, 1e-6, Did not converge, —, Interrupted

A03 was the fastest run within 0.1% of the reference. It reached 200 km
three days later than A01 and took 382 s to compute, compared with 965 s
for A01. Groups B and C used the A03 accuracy of 1e-9.

Group B — Constant space weather
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group B varied F107 and F107A together and held Kp constant within each
run. Each cell gives the case identifier and elapsed time to 200 km in days.

.. csv-table:: Time to 200 km under constant solar flux and geomagnetic activity
   :header: "F107 = F107A (SFU)", "Kp = 1", "Kp = 3", "Kp = 5"
   :align: center

   70,  B01 (> 9125), B02 (> 9125), B03 (> 9125)
   100, B04 (> 9125), B05 (> 9125), B06 (7511)
   150, B07 (4073), B08 (3431), B09 (2858)
   200, B10 (1938), B11 (1698), B12 (1471)
   250, B13 (1153), B14 (1035), B15 (926)

At Kp = 3, increasing the flux from 150 to 250 SFU shortened the time to
200 km from 3431 to 1035 days. At 150 SFU, raising Kp from 1 to 5 shortened
it from 4073 to 2858 days. B15 reached 200 km first, at 926 days. B01–B05
all exceeded the observation window, leaving their relative lifetimes unresolved.

.. figure:: curves/golds-decay-manual-params.*
   :align: center
   :alt: Spacecraft altitude in kilometres versus elapsed time in days for the Group B simulations.

   Orbital decay under constant solar flux (F107 = F107A) and geomagnetic
   activity (Kp). Each curve represents one Group B case.

Group C — Schatten forecasts
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group C used historical CSSI indices and time-varying Schatten forecasts.
Each cell gives the case identifier and elapsed time to 200 km in days for
one combination of forecast intensity and solar cycle timing.

.. csv-table:: Time to 200 km under the nine Schatten forecasts
   :header: "Solar cycle intensity", "Early cycle", "Nominal cycle", "Late cycle"
   :align: center

   −2σ, C01 (> 9125), C02 (> 9125), C03 (8786)
   Nominal, C04 (6398), C05 (6621), C06 (6767)
   +2σ, C07 (3706), C08 (3897), C09 (4020)

The nominal forecast (C05) reached 200 km after **6621 days (18.13 years)**.
The earliest crossing occurred in C07 at 3706 days (10.15 years). Under the
low-intensity forecast, only the late-cycle case (C03) reached 200 km during
the observation window. :numref:`fig:lifetime-analysis` shows how the altitude
histories diverge across the nine forecasts.

.. _fig:lifetime-analysis:

.. figure:: curves/golds-decay-forecast.*
   :align: center
   :alt: Altitude versus elapsed days for the nine Group C solar forecasts.

   GMAT altitude histories for the Group C Schatten forecasts.

Implications for the reentry requirement
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For this assessment, the first descent to 200 km counts as effective reentry.
Seven of the nine Group C forecasts met this criterion within 25 years. C01 and
C02 remained above 200 km at day 9125. Their estimated reentry window of 25 to
30 years extends beyond the simulated period. Since only C01 and C02 missed
the deadline, the probability of meeting it in the nine-scenario model is
:math:`1 - P(C01) - P(C02)`.

The scenario weights were estimated from the 1957–2025 space weather record
distributed with GMAT R2026a. Monthly means of adjusted solar radio flux
(F10.7) and the geomagnetic index Ap were smoothed with a centered 13-month
moving average. The March 2027 launch falls 87 months after the December 2019
solar minimum. To match that phase, each historical sequence started 87 months
after the minimum of one of cycles 19–24 and continued to the next minimum.
Three subsequent cycles were selected from cycles 20–24, allowing repetition.
All :math:`6 \times 5^3 = 750` combinations received equal weight, and each
sequence was truncated to 300 months. Cycle boundaries follow the
`SILSO solar cycle chronology <https://www.sidc.be/SILSO/cyclesmm>`_.

Each sequence was assigned the reentry outcome of its closest Group C forecast
over the same 300 months. The first matching rule minimized the mean squared
F10.7 error. The second summed the mean squared errors for F10.7 and Ap after
scaling each index by the standard deviation of its historical monthly means.
Both estimates use the original nine GMAT propagation outcomes.

.. csv-table:: Effect of the matching rule on estimated reentry within 25 years
   :header: "Matching rule", "Assigned to C01", "Assigned to C02", "Combined weight", "Estimated reentry probability"
   :align: center

   F10.7, 20, 60, 10.7%, 89.3%
   F10.7 and Ap, 8, 62, 9.3%, 90.7%

For the reference orbit and spacecraft properties, both rules give an
**estimated probability of about 90%** for reaching 200 km within 25 years.
Changing the matching rule changes the inferred outcome for a net 10 of 750
sequences, a difference of about 1.3 percentage points.
The 750 sequences reuse a small set of observed cycles, and the calculation
assumes that a sequence and its closest forecast meet or miss the deadline
together. Quantifying uncertainty in the probability would require accounting
for both the limited cycle record and errors in that assumption.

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
