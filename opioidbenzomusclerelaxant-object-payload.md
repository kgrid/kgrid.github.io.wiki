This page is to show a simple "screening/filtering" type of payload for a knowledge object. It raises some issues about keeping objects up-to-date.

### The Code in Pre-Payload Form

# Code to screen a medication list expressed in RXNORM RxCUIs for a variety of opioid and non-opioid medications
# Objective:  Identify regimens where the risk of harm from respiratory depression is real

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

# execution sequence begins here

#def scanForRespiratoryDepressionMeds(info):

opioidGrab = requests.get('https://rxnav.nlm.nih.gov/REST/rxclass/classMembers?classId=N0000175690&relaSource=FDASPL&rela=has_EPC')
#print(opioidGrab.status_code)

benzodiazepineGrab = requests.get('https://rxnav.nlm.nih.gov/REST/rxclass/classMembers?classId=N0000175694&relaSource=FDASPL&rela=has_EPC')
#print(benzodiazepineGrab.status_code)

muscleRelaxantGrab = requests.get('https://rxnav.nlm.nih.gov/REST/rxclass/classMembers?classId=N0000175737&relaSource=FDASPL&rela=has_EPC')
#print(muscleRelaxantGrab.status_code)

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