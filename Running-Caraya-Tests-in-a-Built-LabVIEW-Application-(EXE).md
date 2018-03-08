Note: In order to call Caraya tests in your built LabVIEW Application, you have to explicitly "Aways Include" the Caraya.lvlib library in the exe build spec.

In addition, you need to set the executable to 'Enable debugging' (for now).

Support for running Caraya Tests in a Built LabVIEW Application was added in version ____ (See: [Added support for running Caraya from exe #18](https://github.com/JKISoftware/Caraya/pull/18))

Reasons for running Caraya tests in a built EXE:
1. Testing reuse code that needs to be validated in built exe