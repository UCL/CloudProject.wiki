Welcome to the CloudProject wiki!
## Data movement phase space


Parallelism type | Definition | Key parameters | Applications
-- | -- | -- | --
Strongly parallel | Communications rate = processor rate | >100Gbs, <1microsec | GRID in multi-nodes
Weakly Parallel | Comms - need quick comms to not waste cycles | >100Gbs, <1 microsec | GADGET (Data Parallel tested as well) SWIFT
Loosely Parallel | Small amount of data to be transferred e.g. fitting data | >10Gbs, >10 microsec | UCLCHEM+BAYES
Embarrassingly Parallel | No data transferred | 1Gbs, >10 microsec | MILC (1 node) GRID (1 node)
Data Intensive | IO comms equiv to node-to-node comms | >100Gbs, <1 microsec | GADGET (Data Parallel tested as well)


## Matrix of Applications and systems
Add your name if you are working on it with a link to any wiki page or PR where the steps/information/notes are being held.

--  | Non Cloud | Cloud | Cloud | Cloud | Cloud
-- | -- | -- | -- | -- | --
Application | DiRAC | Azure | Alaska* | GCP | DiRAC cds3cpu (singularity) `module load singularity`
GRID (1nodes) [#3](https://github.com/UCL/CloudProject/issues/3)|   | [David](https://github.com/dpshelio) |  |   |
GRID (up to 16 nodes) [#3](https://github.com/UCL/CloudProject/issues/3) |   |   |   |  [David](https://github.com/dpshelio) ([[notes\|Grid-on-GCP]])  |  
MILC (1 Node) [#4](https://github.com/UCL/CloudProject/issues/4) | [Sam](https://github.com/spco) ([[notes\|MILC-and-TROVE-on-COSMA]])  | [Sam](https://github.com/spco) ([[notes\|MILC-and-TROVE-on-Azure#milc]]) |   |  [Sam](https://github.com/spco) ([[notes\|MILC-and-TROVE-on-GCP#milc]]) ([[singularity\|MILC-and-TROVE-on-GCP#milc-1]]) |  [Sam](https://github.com/spco) ([[native\|MILC-and-TROVE-on-csd3cpu#milc]]) ([[singularity\|MILC-and-TROVE-on-csd3cpu-(singularity)#milc]])
GADGET [#5](https://github.com/UCL/CloudProject/issues/5) | [Mark](https://github.com/mwoodbri) ([[notes\|SWIFT-and-Gadget-on-cosma#gadget]])   | Mayeul |   |   |  
SWIFT [#6](https://github.com/UCL/CloudProject/issues/6) | [Mark](https://github.com/mwoodbri) ([[notes\|SWIFT-and-Gadget-on-cosma#swift]])   | Mayeul |   |   |  
UCLCHEM+BAYES [#7](https://github.com/UCL/CloudProject/issues/7)/[8](https://github.com/UCL/CloudProject/issues/8) |    [Jon](https://github.com/jonholdship) | |   |   |  
Trove [#13](https://github.com/UCL/CloudProject/issues/13) | [Sam](https://github.com/spco) ([[notes\|MILC-and-TROVE-on-COSMA]])  | [Sam](https://github.com/spco) ([[notes\|MILC-and-TROVE-on-Azure#trove]]) |   | [Sam](https://github.com/spco) ([[notes\|MILC-and-TROVE-on-GCP#milc]]) ([[singularity\|MILC-and-TROVE-on-GCP#trove-1]]) |  [Sam](https://github.com/spco) ([[native\|MILC-and-TROVE-on-csd3cpu#trove]]) ([[singularity\|MILC-and-TROVE-on-csd3cpu-(singularity)#trove]])

`*` - towards the end. To test how it's shared across different sites (Cambridge and RAL)