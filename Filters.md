This page is concerned with post-processing filters and image resources. All of the filter Api methods return a binary response representing the filtered image media that is encoded in a format described by the _Content-Type_ header. The default format is PNG (image/png), however, the response can be controlled by the caller by specifying a desired media format in the _Accept_ header. The following are accepted values for the _Accept_ header:

| Accept     | Response schema            |
| ---------- | -------------------------- |
| image/png  | PNG format                 |
| image/tiff | TIFF format                |
| image/jpeg | JPEG format                |
| image/gif  | GIF format                 |

Note that only PNG and TIFF formats support 16-bit gray scale images. All other types are compressed and may contain some data loss.


## Unmap Image <a name="Unmap-Image"></a>

```
POST/images/{id}/filters/unmap
```

This method removes the gamma map described by <a href="#LutInfo">LutInfo</a> and returns the original image.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?      | Description                                        |
| --------           | --------      | -------------      | --------------------------                        |
| `id`                 | string        |  Yes                | Id of the image resource to process    |

### Responses

200 Success

400 Supplied Lutinfo contains invalid parameters

404 Image resource not found

Response schema: image/*

The body of a successful response will contain binary data in the format defined by the Content Type header (typically, image/png).

### Request

Request body schema: application/json

#### Body

The <a href="#LutInfo">LutInfo</a> describing the mapping that was applied to the image resource.

#### Example

```
{
 "gamma": 2.3,
 "slope": 65535,
 "offset": 0,
 "totalGrays": 4096,
 "minimumGray": 3612,
 "maximumGray": 418
}

```

## Apply Select Filter <a name="Apply-Select-Filter"></a>

```
POST/images/{id}/filters/select
```

This method applies the Select Filter to the specified image resource and returns the filtered image. This filter is optimized for images acquired from Xios XG Select and Schick (CDR) Elite sensors.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?      | Description                            |
| --------       | --------    | -------------   | --------------------------             |
| `id`           | string      |  Yes            | Id of the image resource to process    |

### Responses

200 Success

400 Supplied SelectFilter contains invalid parameters

404 Image resource not found

Response schema: image/*

The body of a successful response will contain binary data in the format defined by the Content Type header (typically, image/png).

### Request

The parameters used to process the image

Request body schema: application/json

#### Body

| Name                 | Type        | Description              |
| --------             | --------    | --------------------     |
| `enhancementMode`    | string	     | The Select enhancement mode. Enum: <ul> <li>`smooth` -  similar to `general` in <a href="#Apply-Supreme-Filter">Apply Supreme Filter</a>, but smoother <li>`edgeLow` - similar to `general` in <a href="#Apply-Supreme-Filter">Apply Supreme Filter</a>, but with low sharpness <li>`edgeHigh` - similar to `general` in <a href="#Apply-Supreme-Filter">Apply Supreme Filter</a>, but with high sharpness <li>`edgePro` - similar to `edgeHigh` but with more brightness and contrast </ul>    |
| `lutInfo`            | object <a href="#LutInfo">(LutInfo)</a> | Describes the lookup table (LUT) mapping applied to an image. This information should be obtained from the `ImageInfo` property of the image acquired from the Modality API.   |


#### Example

```
{
 "enhancementMode": "edgePro",
 "lutInfo": {
    "gamma": 2.3,
    "slope": 65535,
    "offset": 0,
    "totalGrays": 4096,
    "minimumGray": 3612,
    "maximumGray": 418
  }
}

```

## Apply Supreme Filter <a name="Apply-Supreme-Filter"></a>

```
POST/images/{id}/filters/supreme
```

This method applies the Supreme Filter to the specified image resource and returns the filtered image. This filter is optimized for images acquired from Xios XG Supreme and Schick 33 sensors.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?      | Description                                        |
| --------       | --------    | -------------   | --------------------------                        |
| `id`           | string      |  Yes            | Id of the image resource to process    |

### Responses

200 Success

400 Supplied SupremeFilter contains invalid parameters

404 Image resource not found

Response schema: image/*

The body of a successful response will contain binary data in the format defined by the Content Type header (typically, image/png).

### Request

The parameters used to process the image

Request body schema: application/json

#### Body

| Name                                 | Type               | Description              |
| --------                             | --------           | --------------------      |
| `task`                               | string	            | The task associated with the filter. Enum: <ul><li>`general` - emphasis on general tooth and bone but without metal detection <li>`endodontic` - same as `general` but with metal detection <li>`periodontic` - similar to `endodontic` but with more emphasis on soft tissue areas<li>`restorative` - more emphasis on areas related to dental restorations <li>`hygiene` - similar to `general` but with a lighter overall tone</ul>    |
| `binningMode`                      | string	            | The binning mode used when the image was acquired. Must be obtained from the `AcquisitionInfo` object of the `ImageInfo`. Enum: <ul><li>binned2x2 - Four pixels are combined to form a single pixel. The resolution of the exposure is lower but less storage space is required. <li>unbinned - Provides maximum image quality</ul>    |
| `sharpness`                          | number (float)     | The sharpness to apply to the image expressed as a percentage in the range 0-100   |
| `lutInfo`                            | object <a href="#LutInfo">(LutInfo)</a> | Describes the lookup table (LUT) mapping applied to an image. This information should be obtained from the `ImageInfo` property of the image acquired from the Modality API.  |


#### Example

```
{
"task": "general",
"binningMode": "unbinned",
"sharpness": 70,
"lutInfo": {
  "gamma": 2.3,
  "slope": 65535,
  "offset": 0,
  "totalGrays": 4096,
  "minimumGray": 3612,
  "maximumGray": 418
  }
}

```

## Apply AE Filter <a name="Apply-AE-Filter"></a>

```
POST/images/{id}/filters/ae
```

This method applies the AE Filter to the specified image resource and returns the filtered image. This filter is optimized for images acquired from Xios AE and Schick AE sensors.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type          |  Required?          | Description                                        |
| --------       | --------      | -------------       | --------------------------                        |
| `id`           | string        |  Yes                | Id of the image resource to process    |

### Responses

200 Success

400 Supplied AEFilter contains invalid parameters

404 Image resource not found

Response schema: image/*

The body of a successful response will contain binary data in the format defined by the Content Type header (typically, image/png).

### Request

The parameters used to process the image

Request body schema: application/json

#### Body

| Name                    | Type                                        | Description              |
| --------                | --------                                    | --------------------      |
| `task`                  | string	                                | The task associated with the filter. Enum: <ul><li>`general` - balanced for general tooth and bone display<li>`endodontic` - emphasis on root apices, pulp chamber, lamina dura, periodontal ligament, and cementum<li>`periodontic` - emphasis on alveolar and crestal bone and calculus<li>`restorative` - emphasis on enamel, dentin, DEJ, and CEJ  </ul>    |
| `sharpness`             | number (float)                                 | The sharpness to apply to the image expressed as a percentage in the range 0-100   |
| `lutInfo`               | object <a href="#LutInfo">(LutInfo)</a>     | Describes the lookup table (LUT) mapping applied to an image. This information should be obtained from the `ImageInfo` property of the image acquired from the Modality API.   |


#### Example

```
{
"task": "general",
"sharpness": 70,
"lutInfo": {
  "gamma": 2.3,
  "slope": 65535,
  "offset": 0,
  "totalGrays": 4096,
  "minimumGray": 3612,
  "maximumGray": 418
  }
}

```

## Models
To reduce the repetition of long descriptions in the documentation, complex objects are collected in this section. 

### <a name="LutInfo"></a> LutInfo 

| Name               | Type                        | Description                                                                     |
| --------           | --------                    | --------------------                                                            |
| `gamma`            | number (double)     | Gamma value used in map                                               |
| `slope`            | number (double)     | Slope value used in map                                                   |
| `offset`           | number (double)     | Offset value used in map                                                  |
| `totalGrays`       | number (integer)    | Total number of gray values in original (unmapped) image   |
| `minimumGray`      | number (integer)    | Minimum gray value in original (unmapped) image              |
| `maximumGray`      | number (integer)    | Maximum gray value in original (unmapped) image             |

Back to <a href="#Unmap-Image">Unmap Image</a> or <a href="#Apply-Select-Filter">Apply Select Filter</a> or <a href="#Apply-Supreme-Filter">Apply Supreme Filter</a> or <a href="#Apply-AE-Filter">Apply AE Filter</a>