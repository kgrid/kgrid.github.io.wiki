# Opioid-Benzodiazepine-Muscle Relaxant Screening Object
This object is intended to be used to "screen" lists of medications to find cases where medications from two or three different therapeutic categories - opioids, benzodiazepines, and muscle relaxants - are being used in combination. In those cases the risk of respiratory depression, which is potentially fatal, can be high.

### A simple "screening/filtering" type of payload for a knowledge object. 

# About keeping objects up-to-date.

#### Question: Where should a screening object get the data for it's "screens" from?
In this case, we want to screen for all drugs in 3 different drug classes. Over time the members of these 3 different drug classes change. How can we make it so that the object always has the most up-to-date lists of the drugs in those three classes?

#### Question: When code in an object payload calls on an external service, what is our responsibility regarding "passing thru" errors that are returned by that webservice?
In this case, the RxNORM APIs are used to support the screening procedure. This is not absolutely necessary because the codes needed to do the screening could be hard-coded into the payload.  However, we may not want to prevent objects from making external calls. So how do we think about handling error responses in that case?

# About how much to report as a computed response.

#### Question: Should the output from a knowledge object be compact and specific-to-purpose (e.g., Opioid=Y, Benzodiazepine=N,Muscle Relaxant=Y) OR should the output be more verbose, e.g., listing which drugs were found in each of the categories, OR should the user be able to specify compact or verbose output as a choice?
In the example, only the compact output is shown.

# About dependencies and making code libraries and packages available.

#### Question: How should we work towards helping to ensure that execution stacks for particular computer languages encompass the necessary code libraries or packages to run the code in an object payload?
Here the 'requests' library for Python had to be loaded on my machine for this code to run.

# About not knowing in advance how many 'data points' will be in the input

#### Question: What mechanism in code is needed to handle cases where we have varying amounts of input to an object?
In this case, assuming the input is a list of codes describing the medications on a medication list, then the length of that list will vary according to the medical record from which this list of codes is taken. 

# The Code in Pre-Payload, Uncommented Form

import requests

import re

def makeListOfRxCUIs(t):

      regex = r'<rxcui>(.+?)</rxcui>'

      listMade = re.findall(regex,t)

      return listMade

def lookupDrugsFromRxCUIs (l):

    for drugcui in l:

        print str(drugcui)

        urlNeeded = 'https://rxnav.nlm.nih.gov/REST/rxcui/' + str(drugcui) + '/related?tty=IN'

        drugInfo = requests.get(urlNeeded)

        regex = r'<name>(.+?)</name>'

        drugName = re.findall(regex,str(drugInfo.text))

        print str(drugName)

def opioidCheck(n):   # Check if an RxCUI indiccates an opioid

    if n in opioidList:

        return True

    else:

        return False

def benzodiazepineCheck(n): # Check if an RxCUI indicates a benzodiazepine

    if n in benzodiazepineList:

        return True

    else:

        return False

def muscleRelaxantCheck(n): # Check if an RxCUI indicates a muscle relaxant

    if n in muscleRelaxantList:

        return True

    else:

        return False

opioidGrab = requests.get('https://rxnav.nlm.nih.gov/REST/rxclass/classMembers?classId=N0000175690&relaSource=FDASPL&rela=has_EPC')

benzodiazepineGrab = requests.get('https://rxnav.nlm.nih.gov/REST/rxclass/classMembers?classId=N0000175694&relaSource=FDASPL&rela=has_EPC')

muscleRelaxantGrab = requests.get('https://rxnav.nlm.nih.gov/REST/rxclass/classMembers?classId=N0000175737&relaSource=FDASPL&rela=has_EPC')

rxcuis = ['2101','10767']

ocheck = False
bcheck = False
mcheck = False

opioidList = makeListOfRxCUIs(opioidGrab.text)
print str(opioidList)

benzodiazepineList = makeListOfRxCUIs(benzodiazepineGrab.text)
print str(benzodiazepineList)

muscleRelaxantList = makeListOfRxCUIs(muscleRelaxantGrab.text)
print str(muscleRelaxantList)

lookupDrugsFromRxCUIs(opioidList)
lookupDrugsFromRxCUIs(benzodiazepineList)
lookupDrugsFromRxCUIs(muscleRelaxantList)

for cui in rxcuis:   # Scan a list of RxCUIs to identify any of three classes

    otemp = opioidCheck(cui)

    if otemp == True:

        ocheck = True

        continue

    btemp = benzodiazepineCheck(cui)

    if btemp == True:

        bcheck = True

        continue

    mtemp = muscleRelaxantCheck(cui)

    if mtemp == True:

        mcheck = True

print("Opioid? " + str(ocheck) + " Benzodiazepine? " + str(bcheck) + " Muscle Relaxant? " + str(mcheck))