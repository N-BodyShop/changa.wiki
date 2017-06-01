# PLACEHOLDER PAGE: Radiation code is currently on the private branch. Will be moved when I have wiki access #

Table of Contents
============
* [Introduction](#Introduction)
* [Compile Time Flags](#Compile-Time-Flags)
* [Parameters](#Parameters)
* [Code Structure](#Code-Structure)
* [Outputs](#Outputs)
* [Examples](#Examples)

Introduction
============
Implementation of Rory Wood's GASOLINE2 radiation code in ChaNGa by McMaster University postgrad student Thomas Mudway, supervised by James Wadsley.

2 branches
* radiation - Most recent stable build
* radiation_nightly - cronjob that uploads the most current version of the code every weekday at 11PM eastern. This is mostly for backup purposes

Current status: Both local and remote walking for optically thin approximation

Compile Time Flags
============
* RADIATION - enables radiation
* IORDDEBUG - enables calculation number output


Parameters
============
* bDoRadiation - Turns radiation on
* dThetaRad - radiation opening angle
* bOpticallyThin - Enable optically thin approximation (Disabling throws an error and crashes till opt. thick is implimented)
* dLuminosity - Sets base star luminosity
* dRadSoft - Sets radiation softening length (Currently has no effect. May be removed)
* dRadPeriodicity - Enables periodicity for radiation (will immediately crash code till we have solution to olbers paradox)
* bRadBackground - enables background radiation particles (Not yet implemented)

Code Structure
============

Outputs
============
* .flux - flux of each gas particle
* .lum - luminosity of each star particle
* .radcount - number of radiation calculations for each particle (will likely split into ones for p-p and p-n later)

Examples
============