# General notes

The main purpose of Qucs-S project is to provide an open-source and cross-platfrom replacement for proprietary circuit simulation software like MicroCAP (abandonware, Windows-only) and LTspice (Windows-only). In addition Qucs-S provides a set of advanced simulation features for RF circuits and microelectronics, which is not implemented in freeware proprietary tools. 

# SPICE support

The support of SPICE models is a critical point for engineering application of circuit simulation software. All semiconductor devices vendors provide SPICE models for its ICs and discrete devices. The simulator not supporting SPICE could have only very limited academic application. Qucs-S uses Ngspice kernel for circuit simulation with SPICE. The Ngspice is preferred simulation kernel for Qucs-S. The following tasks should be done to improve the SPICE support in Qucs-S. 

* Provide an easy way for user to integrate third party SPICE models for both primitive devices and subcircuits [#755](https://github.com/ra3xdh/qucs_s/issues/755), [#786](https://github.com/ra3xdh/qucs_s/issues/786)
* Keep the continuous synchronization of Qucs-S GUI and Ngspice backend new features [#867](https://github.com/ra3xdh/qucs_s/issues/867)
* Extent the component libraries with new SPICE models [#1160](https://github.com/ra3xdh/qucs_s/issues/1160) [#1251](https://github.com/ra3xdh/qucs_s/issues/1251) and other 

# RF simulation and QucsatorRF

Another key feature of Qucs-S is advanced RF simulation. Not all RF analysis could be implemented using the SPICE backend. The QucsatorRF https://github.com/ra3xdh/qucsator_rf/ serves to fill this gap. This is a specialized simulation backend for RF and microwave devices. The following extentions could be implemented for QucsatorRF

* Provide continuous maintenance of QucsatorRF source to ensure it compiles with modern C++ compilers
* Improve SPICE compatibility of files format converter Qucsconv
* Extent existing transmission lines models: [#16](https://github.com/ra3xdh/qucsator_rf/pull/16)
* Fix reported problems with S-parameter simulation convergence: [#37](https://github.com/ra3xdh/qucsator_rf/issues/37) [#32](https://github.com/ra3xdh/qucsator_rf/issues/32)
* Switch QucsatorRF from ADMS to OSDI interface for Verilog-A models integration

# Model extraction

This is another long term task. SPICE models extraction for primitive devices (BJT, MOSFET, JFET) is very important for proper circuit simulation. The SPICE models must be extracted from the I-V curves measurement. Currently there is no open-source software for SPICE models extraction. The abandonware MicroCAP package has a *Model* tool for SPICE models extraction for semiconductor devices. I propose to develop an utility that will act similar to this proprietary tool.

* Import CSV measurement IV-curve data
* Tune model properties to perform simulated and measured IV-curve fitting
* Automatic optimization of model properties
* Generate SPICE modelcard

![image](https://github.com/user-attachments/assets/bfd80f3b-ec89-4a9a-b0f8-2253fc141f2c)


# OpenEMS integration

OpenEMS is a free electromagnetic simulator. It would be an excellent to add a sort of OpenEMS integration with Qucs-S GUI. It is a task for the far future. 

# Microelectronics

Many open microelectronics PDKs like Google Skywater 130nm or IHP Open PDK recommend Ngspice as the simulation kernel. It is planned to provide a way to integrate PDK models in Qucs-S GUI: [#876](https://github.com/ra3xdh/qucs_s/discussions/876)

# Refactoring

These tasks don't directly affect the circuit simulation or application GUI appearance, but allow to improve the code readability and simplify the maintenance. 

* Keep the synchronization with modern C++ features. A large part of Qucs-S code was designed for C++98. It would benefit from using new features introduced in C++ >= 11. See [#1266](https://github.com/ra3xdh/qucs_s/pull/1266)
* Migrate hardcoded C++ devices to XML: https://github.com/ra3xdh/qucs_s/issues/1047 This will allow to add new devices without C++ programming
* Implemented by [#1266](https://github.com/ra3xdh/qucs_s/pull/1266) ~~Get rid of Qt3 wrappers (mainly Q3PtrList). The code still use a shim for Q3PtrList. It works fine, but this code is not a good. See [#748](https://github.com/ra3xdh/qucs_s/issues/748)~~ 

# Documentation

A good documentation is one of the key points to attract new users. The documentation of Qucs-S still be under construction. See [#554](https://github.com/ra3xdh/qucs_s/issues/554) for the plans for documentation writing. The contribution is welcome. 

# Contribution

Qucs-S is open for everyone's contribution. Make a pull request in Github repository https://github.com/ra3xdh/qucs_s to contribute. Some of the tasks like library design even don't require programming knowledge.  