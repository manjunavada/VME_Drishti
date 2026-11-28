Procedure to use the Log collecting tool "VME_Drishti_v*.sh"


1. Download the tool VME_Drishti_v7.sh.rar file to the Ubuntu KVM host or the VME appliance where the issue is observed, and unzip the file.
2. Login as root.
3. Move the script VME_Drishti_v*.sh to the directory where you would like to save the output file (ex: /home/admin).
4. Set executable permission on the script:

# chmod 755 VME_Drishti_v*.sh

5. Execute the script from that directory:

./VME_Drishti_v*.sh

An output file will be created in the current directory with a name in the format:
collect_<hostname>_<YYYYMMDD_HHMMSS>.tar.gz
