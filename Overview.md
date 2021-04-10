The Dentsply Sirona Intraoral Filters API is a RESTful API that can be used to manage image resources and to apply custom filters.

The API is separated into two functional categories: 

1. [`Images`](Devices): includes the methods for managing image resources
2. [`Filters`](Images): includes the methods for applying filters to image resources.

The API can be used as described in this documentation without the presence of Sidexis software.

## Typical Use Cases

The Dentsply Sirona Intraoral Modality API can be used with images from the following sensors, including the following:

* 	Schick AE / Xios AE
* 	Schick 33 / Xios XG Supreme
* 	Schick Elite / Xios XG Select.

## Document Structure

Each API call described in the documentation is divided into several sections. Let's look at those more closely. 

API calls are described on either the [`Images`](http://schickswlinux.schicknt.com/gitea/Sidexis/ds-io-filters-api-docs/wiki/Images) or the [`Filters`](http://schickswlinux.schicknt.com/gitea/Sidexis/ds-io-filters-api-docs/wiki/Filters) page of the documentation. If you are looking for methods that retrieve or upload intraoral images from compatible sensors, you will find them on the `Images` page. For methods that apply the custom filters themselves, these are described on the `Filters` page.

### Methods

In this section you can find a brief introduction of what each API method does and how it can be used. The methods supported by the DS Intraoral Modality can be categorized by the following actions:

1. `GET` – Retrieves image resources
2. `POST` – Creates an image resource from a Modality session
3. `DELETE` – Deletes an image resource.

The verbs `GET`, `POST`, and `DELETE` represent different ways in which an API method can accomplish a specific task. Each request also requires a base URL, which includes the version of the REST API, forming the following as an example: 

`https://localhost:43809/api/dsio/filters/v1` 

To refine the request further, choose either the images or the filters path, and any additional routes, described by the API, to complete the request, as in the following example for the Get Image Resource method: 

`https://localhost:43809/api/dsio/filters/v1/images/{id}`

### Authorization

This section contains a list of authorization methods that support and validate API requests.

### Requests

Several methods include a request body, sometimes referred to as a payload, as an object in the form of JSON data. The following methods include a request body:

1. `POST` – References an image in the current modality session
2. `POST` – Describes the mapping applied to the image resource
3. `POST` – Describes the parameters used to process the image.

Additional information is supplied in the Body section.

### Path Parameters

Some methods require path parameters. A common path parameter for images methods is the `sessionId`, which is part of the endpoint needed for actions such as retrieving information about an image acquisition session:

`(GET /acquisition/{sessionId})`

In another example, a `sessionId` and an `imageId` are both required parameters when requesting detailed information about a particular image in the current acquisition session:

`(GET /acquisition/{sensorId}/images/{imageId})`