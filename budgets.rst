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

From its proposed 550 km Sun-synchronous orbit, GOLDS-UFSC will gradually
lose altitude through atmospheric drag. The simulations estimate how long
the spacecraft takes to reach 200 km, the altitude used here as a proxy for
reentry. They stop at that altitude, before physical reentry, and therefore
do not assess fragmentation or the risk of casualties on the ground.

The same reference orbit will also serve as the starting point for estimating
how much data GOLDS-UFSC can downlink to Florianópolis and Natal during its
first 60 days in orbit.

Reference Orbit
---------------

The simulations use the target orbit and planned launch date in
:numref:`tab:orbit-parameters`. The nominal altitude of 550 km is 50 km above
the recommended altitude. The lifetime analysis examines what this orbit
means for the mission's 25-year reentry requirement.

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

Orbit Propagation
-----------------

In the General Mission Analysis Tool (GMAT) R2026a :cite:`gmat`, the
simulation starts with the spacecraft at apogee, 556.93 km above Earth.
It next crosses the equator heading south at 13:35:37 UTC, at a longitude
of 1.077° W. This corresponds to about 13:31 local mean solar time, roughly
one minute from the target. The assumed separation state and epoch are
preliminary until the launch provider confirms them.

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

The 2U spacecraft has a reported mass of 2.15 kg, and its body faces measure
0.0100 or 0.0227 m². Its effective drag area in flight depends on its attitude
and the geometry of its appendages. The simulations use the smaller face as a
fixed drag area and assume a dry mass of 2.20 kg. Together with the drag
coefficient of 2.2, these values give a ballistic coefficient of 100 kg/m².
Using the reported mass would reduce that value to 97.73 kg/m².

.. csv-table:: GMAT decay campaign settings
   :header: "Parameter", "Setting"
   :align: center

   Earth gravity, EGM96 (degree and order 4)
   Third-body gravity, Off
   Atmospheric density and drag, NRLMSISE-00 and spherical drag
   Solar radiation pressure, On
   Integrator, Adaptive RungeKutta89
   Initial integration step, 600 s (300 s in A06)
   Minimum / maximum step, 0.001 s / 2700 s
   Accuracy control, Stop on violation after at most 50 attempts
   Integrator accuracy, Varied in Group A (1e-9 in Groups B and C)
   Output sampling, Daily and at termination

GMAT recorded the altitude above Earth's reference ellipsoid once a day.
Between outputs, it checked when the spacecraft first reached 200 km,
locating the crossing with a tolerance of 1e-7 km.

Orbital Lifetime
----------------

All 30 simulations began with the same orbit and spacecraft properties.
Group A used six runs to select an integrator tolerance. With that tolerance
fixed, Group B used 15 runs to isolate the effects of sustained solar and
geomagnetic activity. Group C then followed orbital decay under nine
time-varying space weather forecasts.

The tables give the time from insertion to the first 200 km crossing, rounded
to the nearest day. For Group B, the observation window was 9125 days. The
Group C simulations continued until all nine trajectories reached 200 km.

Group A — Numerical convergence
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Group A held the daily and averaged solar radio flux (F107 and F107A) at
150 solar flux units (SFU) and the geomagnetic activity index (Kp) at 3.
Relative differences use the fractional-day event times, with A01 as the reference.

.. csv-table:: Effect of integrator accuracy on the time to 200 km
   :header: "Case", "Accuracy", "Time to 200 km (days)", "Difference from A01 (%)", "Computing time (s)"
   :align: center

   A01, 1e-11, 3428, 0.000, 965
   A02, 1e-10, 3428, 0.004, 557
   A03, 1e-9, 3431, 0.080, 382
   A04, 1e-8, 3468, 1.138, 304
   A05, 1e-7, 4002, 16.719, 322
   A06, 1e-6, Interrupted, —, Interrupted

A03 reached 200 km about three days later than A01, a difference of 0.080%.
It took 382 s to run, compared with 965 s for A01, making it the fastest run
within 0.1% of the reference. Groups B and C therefore used its tolerance of
1e-9. The run with the loosest tolerance, A06, stopped at day 1413 before
reaching 200 km.

Group B — Constant space weather
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Each Group B run held solar flux and geomagnetic activity constant. Reading
across a row shows how the crossing time changed with Kp at a given flux.
Reading down a column shows the effect of increasing F107 and F107A together.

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
it from 4073 to 2858 days. B15 reached 200 km first, at 926 days.

For B01–B05, only lower bounds are available. The final records for B02 and
B05 confirm that both spacecraft trajectories remained above 200 km at day
9125. The bound is less certain for the other three cases. The B01 record
ends at day 6380, and the final records for B03 and B04 are unavailable.

.. figure:: curves/golds-decay-manual-params.*
   :align: center
   :alt: Spacecraft altitude in kilometres versus elapsed time in days for the Group B simulations.

   Orbital decay under constant solar flux (F107 = F107A) and geomagnetic
   activity (Kp). Each curve represents one Group B case.

Group C — Schatten forecasts
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The CSSI space weather observations end in March 2025, before the assumed
launch date. Group C therefore uses monthly Schatten forecasts, which span
March 2026 to March 2056 and cover the nominal disposal deadline. For each
solar flux level (low, nominal or high), the simulations consider an early,
nominal or late solar cycle. The low and high levels correspond to the
forecast's −2σ and +2σ flux values.

The last column shows how much time remains until the spacecraft reaches
200 km if operations end two years after insertion. All conversions use
365.25 days per year.

.. csv-table:: Time to 200 km under the nine Schatten forecasts
   :header: "Case", "Intensity", "Cycle timing", "Days from insertion", "Years from insertion", "Years after operations"
   :align: center

   C01, Low, Early, 9514, 26.05, 24.05
   C02, Low, Nominal, 9233, 25.30, 23.30
   C03, Low, Late, 8786, 24.05, 22.05
   C04, Nominal, Early, 6398, 17.52, 15.52
   C05, Nominal, Nominal, 6621, 18.13, 16.13
   C06, Nominal, Late, 6767, 18.53, 16.53
   C07, High, Early, 3706, 10.15, 8.15
   C08, High, Nominal, 3897, 10.67, 8.67
   C09, High, Late, 4020, 11.01, 9.01

Under the nominal forecast (C05), the spacecraft reached 200 km after
18.13 years. As :numref:`fig:lifetime-analysis` shows, both extremes occurred
with an early solar cycle. High solar activity gave the shortest lifetime
(C07, 10.15 years), and low activity gave the longest (C01, 26.05 years).

.. _fig:lifetime-analysis:

.. figure:: curves/golds-decay-forecast.*
   :align: center
   :alt: Altitude versus elapsed days for the nine Group C solar forecasts.

   GMAT altitude histories for the Group C Schatten forecasts.

Implications for the reentry requirement
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Seven of the nine trajectories reached 200 km within 9125 days of insertion.
Only C01 and C02 crossed later. For disposal planning, the 25-year period
(9131.25 days) begins when operations end. A two-year mission therefore puts
the disposal deadline 27 years (9861.75 days) after insertion. All nine
trajectories reached 200 km by then. The nominal case C05 had 8.87 years
to spare, and even the longest-lived case, C01, had a margin of 0.95 years.

Atmospheric drag continues to lower the orbit even if the spacecraft loses
contact with the ground. Ending operations early does, however, bring the
disposal deadline forward. In C01, operations would need to last about
1.05 years or longer for the remaining time to 200 km to fall within 25 years.

To see how closely the nine forecasts resemble past conditions, the analysis
uses the 1957–2025 space weather record distributed with GMAT R2026a. A
centered 13-month moving average smooths the monthly means of adjusted solar
radio flux (F10.7) and geomagnetic activity (Ap).

The planned launch falls 87 months after the December 2019 solar minimum.
Each historical sequence begins at the same point in one of cycles 19–24
and follows that cycle to the next minimum. Three complete cycles drawn
from cycles 20–24, with repetition allowed, extend the sequence. This gives
:math:`6 \times 5^3 = 750` equally weighted sequences. Cycle boundaries follow
the `SILSO solar cycle chronology <https://www.sidc.be/SILSO/cyclesmm>`_.

For each sequence, the analysis compares the first 300 months with the same
period in each forecast. One matching rule selects the forecast with the
smallest mean squared difference in F10.7. The other also includes Ap,
scaling the differences for each index by the standard deviation of its
historical monthly means before summing the two mean squared differences.
Each sequence then takes the crossing time of its closest forecast.

.. csv-table:: Historical sequences assigned to forecasts reaching 200 km within each window
   :header: "Matching rule", "Assigned to C01", "Assigned to C02", "Within 9125 days of insertion", "Within 25 years after operations"
   :align: center

   F10.7, 20, 60, 670/750 (89.3%), 750/750 (100%)
   F10.7 and Ap, 8, 62, 680/750 (90.7%), 750/750 (100%)

Depending on the matching rule, 89.3% or 90.7% of the historical sequences
matched a forecast that reached 200 km within 9125 days of insertion. Every
sequence matched a forecast that reached 200 km within the nominal
post-mission deadline. The 750 sequences draw on a small set of historical
cycles, and their crossing times come from just nine simulated trajectories.
Testing how well those times represent individual sequences would require
propagating the sequences independently. The historical matches and forecast
intensities alone cannot establish a reentry probability or a confidence
interval for orbital lifetime.

The estimates also depend on the assumed orbit, a single atmospheric model
and fixed values for mass and drag area. Once the launch provider confirms
the separation state and epoch, the disposal assessment should be repeated
with those inputs.

Ground Station Access and Data Transfer
---------------------------------------

During the first 60 days after insertion, a pass will count as a contact
window for as long as the spacecraft is above 15° elevation at the station.
The analysis will use the following station locations.

* SpaceLab, Florianópolis (27° 36' 00.9" S, 48° 31' 03.2" W).
* INPE/CRN, Natal (5° 50' 10.1" S, 35° 12' 27.5" W).

.. admonition:: Plot pending GMAT simulation

   Contact windows versus elapsed time, with one row per station.

For each station, the analysis will give the number of passes, the shortest,
average and longest pass durations, and the total contact time. When both
stations can see the spacecraft, the shared interval counts once toward the
time available for downlink. Multiplying the combined contact time in seconds
by the downlink bit rate gives the theoretical data volume in bits, before
protocol overhead and operating losses.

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
