Applies filters to image resources.

## Unmap Image

```
POST/images/{id}/filters/unmap
```

This method removes the gamma map, described by LutInfo, that was applied to the image and return the original image.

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

### Request

The LutInfo describing the mapping that was applied to the image resource.

Request body schema: application/json

#### Body

| Name               | Type                        | Description                                                                     |
| --------              | --------                      | --------------------                                                            |
| `gamma`            | number <double>      | Gamma value used in map                                               |
| `slope`                | number <double>     | Slope value used in map                                                   |
| `offset`               | number <double>     | Offset value used in map                                                  |
| `totalGrays`         | number <integer>    | Total number of gray values in original (unmapped) image   |
| `minimumGray`    | number <integer>    | Minimum gray value in original (unmapped) image              |
| `maximumGray`   | number <integer>    | Maximum gray value in original (unmapped) image             |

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