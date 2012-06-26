## Overview

* [Radar GET - which Radar features are enabled?](#radar_get)
* [Radar PUT - update the enabled Radar features](#radar_put)
* [Openmix GET - which Openmix features are enabled?](#openmix_get)
* [Openmix PUT - update the enabled Openmix features](#openmix_put)
* [Fusion GET - which Fusion features are enabled?](#fusion_get)
* [Fusion PUT - update the enabled Fusion features](#fusion_put)

## <a id="radar_get"></a>Radar - /feature/radar.json (GET)

Which Radar features are enabled?

### Arguments

None

### Example response

```json
{
    "radarFeatureForm": {
        "radarStandardEnabled": true, 
        "secureEnabled": true, 
        "streamingEnabled": true
    }, 
    "success": true
}
```

## <a id="radar_put"></a>Radar - /feature/radar.json (PUT)

Update the enabled features for Radar.

### Arguments

* **radarStandardEnabled** - Boolean
* **secureEnabled** - Boolean
* **streamingEnabled** - Boolean

### Example response

```json
{
    "radarFeatureForm": {
        "radarStandardEnabled": true, 
        "secureEnabled": true, 
        "streamingEnabled": true
    }, 
    "success": true
}
```

## <a id="openmix_get"></a>Openmix - /feature/openmix.json (GET)

Which Openmix features are enabled?

### Arguments

None

### Example response

```json
{
    "openMixFeatureForm": {
        "openMixEnabled": true, 
        "openMixPulseDatafeedEnabled": true, 
        "openMixfusionEnabled": true
    }, 
    "success": true
}
```

## <a id="openmix_put"></a>Openmix - /feature/openmix.json (PUT)

Update the enabled Openmix features.

### Arguments

* **openMixEnabled** - Boolean
* **openMixPulseDatafeedEnabled** - Boolean
* **openMixfusionEnabled** - Boolean

### Example response

```json
{
    "openMixFeatureForm": {
        "openMixEnabled": true, 
        "openMixPulseDatafeedEnabled": true, 
        "openMixfusionEnabled": true
    }, 
    "success": true
}
```

## <a id="fusion_get"></a>Fusion - /feature/fusion.json (GET)

Which Fusion features are enabled?

### Arguments

None

### Example response

```json
{
    "fusionFeatureForm": {
        "fusionDatafeedEnabled": true, 
        "fusionPurgeEnabled": true, 
        "fustionReportingEnabled": true
    }, 
    "success": true
}
```

## <a id="fusion_put"></a>Fusion - /feature/fusion.json (PUT)

Update the enabled Fusion features.

### Arguments

* **fusionDatafeedEnabled** - Boolean
* **fusionPurgeEnabled** - Boolean
* **fusionReportingEnabled** - Boolean

### Example response

```json
{
    "fusionFeatureForm": {
        "fusionDatafeedEnabled": true, 
        "fusionPurgeEnabled": true, 
        "fusionReportingEnabled": true
    }, 
    "success": true
}
```