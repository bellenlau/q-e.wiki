Quartz case: the issue is that deeq is defined via module in  the definition of the wrapping subroutine, and not in the definition of the present routine
So there is always a data check, with or without present. The datum is checked because it is created on device within a module with an enter data directive.

![image](https://user-images.githubusercontent.com/92297273/201391969-ce99530f-6071-473e-8c4d-93366dcc42a9.png)


By using the declare directive, the data check is not done. However, the datum is always mapped on the GPU (which is however what is already done with an enter data create after allocate)