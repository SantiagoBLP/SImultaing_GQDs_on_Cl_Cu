# Simultaing_GQDs_on_Cl_Cu
Simulation of GQDs on Cl over Cu for ELECMI Proposal

Here you can find the code used to simualte figure 2, D.

Summary:
This code builds a graphene quantum dot, adds substrate effects, finds its electronic structure, and visualizes both the energy spectrum and spatial wavefunction maps in a style comparable to STM experiments.

This Python script simulates a graphene quantum dot (GQD) using the Kwant library. It models circular or elliptical graphene islands on a substrate like Cl/Cu(111) and produces plots for energy levels, DOS, LDOS, and STM-like wavefunction maps.

1. Purpose

It builds a graphene quantum dot, adds substrate effects, calculates its electronic states within a given energy window, and visualizes the results (like STM maps).

2. Main parts

Substrate parameters
Defines how the substrate changes onsite energies:

delta_mu: shifts the entire spectrum (doping)

image_coeff and d_min: add a small image-charge term

V_edge: modifies only the edge atoms

mu, kT: Fermi level and temperature (for occupation)

Graphene lattice
Defines a single-orbital (p_z) graphene lattice with nearest-neighbor hopping t1 = -2.7 eV.

Geometry functions

make_circular_gqd(radius_nm)

make_elliptic_gqd(ax_nm, ay_nm, rotation_deg)

They create the atomic structure by including only sites inside a circle or ellipse and removing dangling atoms. They also detect which atoms are at the edges.

Substrate effects
Adds onsite energy corrections for:

Doping (delta_mu)

Edge effects (V_edge)

Image potential (image_coeff/d_min)

Diagonalization
Computes the eigenvalues and eigenvectors of the Hamiltonian in a selected energy range using an iterative solver (eigsh).
It sweeps several center energies to capture all eigenstates in the window, then removes duplicates and sorts them.

Utilities

fermi(): calculates the Fermi occupation

estimate_cnp_from_spectrum(): finds the charge neutrality point (median energy)

edge_weight(): checks how much a state is localized on the edge

KPM DOS and LDOS
Uses Kwant’s kernel polynomial method to estimate:

DOS: density of states vs energy

LDOS: spatial distribution of the local density at selected energies

Visualization

plot_system: shows the dot’s geometry

plot_eigen_hist: histogram of eigenvalues

plot_dos: DOS curve

plot_ldos_maps: LDOS maps at specific energies

Wavefunction overlay (STM-like)
Combines many eigenstates near a target bias into one plot.
Each state is weighted by a Gaussian centered at the chosen bias (energy window and width).
The resulting map is plotted once using blue dots whose size reflects the local |ψ|² intensity.
This mimics an experimental STM constant-current image.

Main function (run_demo)

Builds the circular or elliptical GQD

Adds substrate corrections

Diagonalizes within a chosen energy range

Plots geometry, eigenvalue histogram, DOS, LDOS

Estimates the charge neutrality point

Draws the STM-like overlay around the selected bias

It returns all data (system, energies, wavefunctions, onsite terms).

Example at the end
Runs a 19 nm circular GQD with doping and shows:

Energy levels from -0.8 to +1.5 eV

DOS and LDOS

STM overlay at +0.7 eV bias
