# Proposed Elemental Mapping Methods and Results

## Proposed Approach

This Approach was drafted as a first attempt. Commentary on more ideal methodologies and what will be required to implement them will be given in the results portion of this report.

### Terminology:

**Surrogate** - The Element present in MSTDB-TC which is to be used to represent itself and other elements not present in the database

**Candidate** - An Element not present in MSTDB-TC which will be represented by a Surrogate

***

**Goal:** To Map the entirety of the periodic table to those elements available in MSTDB-TC. This will allow for a more complete, though inherently imperfect, representation of MS behavior. This more complete method will be used to build the DT frameworks so that when more and more accurate data become available the accuracy of these frameworks can be improved rapidly without need for a major overhaul.

### Methodology 

1. Compare Valance States with available data for Standard Potential of ion formation half reactions. "Perfect matches" would be those who have the same available half reactions and whose standard potentials for each nearly match.  

2. Baring a "Perfect Match", we would then compare the half reaction of greatest potential, for example if Candidate X has a 4+, and a 2+ reaction, and the proposed surrogate S has a 2+, 1+ reaction, but the 2+ reaction of both has the greatest potential, and that potential is similar, then these will be considered an appropriate match. 

3. If a given Candidate has no match under the previous descriptions, there are three options available: 1) Match based on similar Electronegativity, 2) Match Based on Similar Melting Point(Elemental or Fluoride?), 3) Determine that there is no available match.

4. Eliminate those elements who have No Suitable Surrogate available (Hydrogen, Oxygen and other non-halogen Pblock elements)

### "Accuracy Assessment"

Out of an interest in determining the "accuracy" or how justifiable a given paring the following assessment is suggested. 

* Each Pairing of a Candidate with a surrogate will be given a score:

   1 - Good Paring (Meets Conditions in Methodology step 2.)

   2 - Decent Paring (Meets Conditions in Methodology step 3.)

   3 - Poor Paring (Meets Conditions in Methodology step 4.)

* Some Key Metrics Relating to Chemical Similarity will also be recorded
   * Difference between greatest/most matched Standard Potential of Candidate and Surrogate
   * Electronegativity
   * Electron Affinity
   * Melting Point

***

## Results 

### Graphical Representation of Elemental Mapping 

### Elemental Mapping Report 

### Next Steps: Improved Methodologies, Barriers and Important Assessments

### Code 