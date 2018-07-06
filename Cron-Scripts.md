Welcome to the ProtoDUNE_Cron wiki!

***
# Notes For Debugging Scripts
There are certain cases where the cron jobs will not run property if features in the repositories have failed.  For example:
* If the PandoraMonitoring package is deleted and rebuilt, the MakeFile needs editing to use the c++14 standard.  This is only necessary because the root version used by LArSoft was built with this standard and so the change is not in the official PandoraMonitoring repository.