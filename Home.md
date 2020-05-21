Welcome to the SimElectricity wiki!

Master branch build status
[![Build Status](https://travis-ci.org/RoyalAliceAcademyOfSciences/SimElectricity.svg?branch=master)](https://travis-ci.org/RoyalAliceAcademyOfSciences/SimElectricity)

Latest build:
download_url: https://s3-ap-northeast-1.amazonaws.com/kagurazaka-mana/RoyalAliceAcademyOfSciences/SimElectricity/176/176.1/build/libs/SimElectricity-1.0.0.jar

**For Players:**
- 35kV-10kV Transformer Construction (English version not available for now)
- [35kV 10kV大型变压器建造](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/wiki/35kV-10kV%E5%A4%A7%E5%9E%8B%E5%8F%98%E5%8E%8B%E5%99%A8%E5%BB%BA%E9%80%A0%5B%E4%B8%AD%E6%96%87%E7%89%88%5D) Chinese version of "35kV-10kV Transformer Construction"

**For Developers:**
- [Obtain the Source Code, Build and Test](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/wiki/Obtain-the-Source-Code,-Build-and-Test)
- [Contribute to this project](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/wiki/Contributing)
- [API](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/wiki/Using-the-API)
- [Introduction to the EnergyNet](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/wiki/Introduction-to-the-EnergyNet-%5BEnglish-Version%5D)
- [能源网简介](https://github.com/RoyalAliceAcademyOfSciences/SimElectricity/wiki/EnergyNet%E8%83%BD%E6%BA%90%E7%BD%91%5B%E4%B8%AD%E6%96%87%E7%89%88%5D) Chinese version of "Introduction to the EnergyNet"

Download the latest build (Linux command):
```
BuildId=$(curl "https://api.travis-ci.org/repos/RoyalAliceAcademyOfSciences/SimElectricity/builds.json?branch.name=master&limit=1&build.event_type=push" --silent | grep -o \"number\":\"[0-9]* | head -n 1 | tr '\"' '\n' | tail -1)
wget https://s3-ap-northeast-1.amazonaws.com/kagurazaka-mana/RoyalAliceAcademyOfSciences/SimElectricity/$BuildId/$BuildId.1/build/libs/SimElectricity-1.0.0.jar
```

