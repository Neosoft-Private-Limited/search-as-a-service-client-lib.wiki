
# How To Import Jar in Eclipse IDE

* There are two methods to import client lib Jar in Eclipse IDE are given below 

### Method 1

* Right click on your project->Build Path->Configure Build Path.

* Click on libraries (it's generally .jar file).

* Select Add External JARs.

* Select the jar file from the required folder.

* Click and Apply and Ok.

### Method 2

* Right click on your project->properties->java build path

* select the libraries (its generally .jar file)

* click on the dropdown of the libraries to expand the settings-> select Add External JARs.

* Select the jar file from the required folder.

* Click and Apply and Ok.

### Add dependencies

* After Adding the jar File we need to add dependencies in the build.gradle file.

* click on your project->build.gradle-> dependencies

* Add dependencies in the dependencies section

* For Example:-

```

 dependencies {
	// Add local jar
	implementation files('lib/saas-clientlib-fat-0.0.1-SNAPSHOT.jar')
    }


```
# ManageTables API

### How to CREATE Table by Importing  JAR

* For CREATE a Table we are using the service layer, In the service layer, there is create a method which is taking two parameter tableName and ManageTableDTO.

For Example:-

*  We are creating the entity class ManageTableDTO with parameters tableName, SKU, schemaName,attributes.

```

@Data
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class ManageTableDTO {
	private int responseStatusCode;
	private String responseMessage;

	private String tableName;
	private String sku;
	private String schemaName;
	private List<SchemaFieldDTO> attributes;

}

```
* For Example:-

* For this API we are creating a table, so for that, we have to write create method and pass ManageTableDTO.


```

	ResponseEntity<ManageTableDTO> create(

		@RequestBody ManageTableDTO newSolrSchemaDTO) {

		ManageTableDTO manageTableDTO= manageServicePort.create(newSolrSchemaDTO.getTableName(),
				newSolrSchemaDTO);
		
		if (solrResponseDTO.getResponseStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}

```

### How to UPDATE Table by Importing  JAR

* For updating a Table we are using the service layer, In the service layer, there is an update method which is taking parameters tableName and attributes, name, and statusCode.

```

@Data
@NoArgsConstructor
@EqualsAndHashCode
public class ManageTableResponseDTO {

	private String tableName;
	private String name;
	private List<SchemaFieldDTO> attributes;
	private int statusCode;

}

```

* For Example:-

* For this API we are updating a table, so for that, we have to write an update method and pass ManageTableDTO.

```
	public ResponseEntity<ManageTableResponseDTO> update(@PathVariable String tableName,
			@RequestBody SchemaDTO newSchemaDTO) {
		ManageTableResponseDTO solrSchemaDTO = manageTableServicePort.update(tableName, newSchemaDTO);
		ManageTableResponseDTO solrResponseDTO = new ManageTableResponseDTO(solrSchemaDTO);
		if (solrResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
	}

```



### How to DELETE Table by Importing  JAR


* For DELETE a Table we are using the service layer, In the service layer, there is a DELETE method which is taking parameter tableName.



```
@Data
@NoArgsConstructor
@EqualsAndHashCode
@Builder
@AllArgsConstructor
public class ResponseDTO {

    private int statusCode;
    private String name;
    private String message;
}

```
* For Example:-

* For this API we are deleting a table, so for that, we have to write a delete method and pass ManageTableDTO.

```
	public ResponseEntity<ResponseDTO> delete(

			@PathVariable String tableName) {
		ResponseDTO solrSchemaResponseDTO = manageTableServicePort.delete(tableName);
		if (solrSchemaResponseDTO.getStatusCode() == 200)
			return ResponseEntity.ok().body(solrSchemaResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrSchemaResponseDTO);

	}

```




### How to GET Table by Importing  JAR

* For getting a Table we are using the service layer, In the service layer, there is a GET method which is retrieving the data.


```
@Data
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class GetListItemsResponseDTO {
    private int statusCode;
    private String message;
    private List<String> items;
}

```

* For this API we are getting a table, so for that, we have to write a Get method.

```

    public ResponseEntity<GetListItemsResponseDTO> getTables() {
		

		GetListItemsResponseDTO solrGetCollectionsResponseDTO = manageTableServicePort.getTables();
		

		if (solrGetCollectionsResponseDTO.getStatusCode() == 200) {
			return ResponseEntity.status(HttpStatus.OK).body(solrGetCollectionsResponseDTO);
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrGetCollectionsResponseDTO);
		}


```


### How to GET capacityplans by Importing  JAR 

* For getting capacityplans we are using the service layer, In the service layer,


```
@Data
@NoArgsConstructor
@EqualsAndHashCode
public class GetManageCapacityPlanDTO {

	 private List<CapacityPlanDTO> plans;
}

```
* For Example:-

* For this API we are getting all the capacityplans so for that, we have to write an capacityPlans method.

```


	@GetMapping("/capacity-plans")
	public ResponseEntity<GetManageCapacityPlanDTO> capacityPlans() {
		GetManageCapacityPlanDTO getCapacityPlanDTO = manageTableServicePort.capacityPlans();
          return ResponseEntity.status(HttpStatus.OK).body(getCapacityPlanDTO);
	}
```

### How to GET Schema by Importing  JAR 

* For getting a Schema we are using the service layer, In the service layer, there is a getschema method which is retrieving the Schema.

```

@Data
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode
public class TableSchemaResponseDTO {
	private int statusCode;
	private String message;
	private String tableName;
	private String schemaName;
	private List<SchemaFieldDTO> attributes;
	private String name;
	}

```


* For Example:-

* For this API we are getting Schema, so for that, we have to write an getSchema method.


```
   public ResponseEntity<TableSchemaResponseDTO> getSchema(@PathVariable String tableName) {
		TableSchemaResponseDTO tableSchemaResponseDTO = manageTableServicePort.getTableSchemaIfPresent(tableName);
		if (tableSchemaResponseDTO.getStatusCode() == 200)
			return ResponseEntity.status(HttpStatus.OK).body(tableSchemaResponseDTO);
		else
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(tableSchemaResponseDTO);
	}


```
# DocumentUploads:-

### How to Upload NRT Documents By Importing  JAR 

* For Upload Documents we are using the service layer. in the service, there is a  documents method which is taking Three parameters which are collectionName, ClientID, and NRT Documents.

* In the NRT Documents  we are passing String  as a JSON Array Formate
 
For Example:-

```
[
  {
    "id" : 24,
    "color" : blue,
    "author" : "asdfasdf"   
  }
]
```

*  We are creating  Entity class ResponseDTO with three parameters statusCode, name, responseMessage.

```
@Data
@NoArgsConstructor
@EqualsAndHashCode
@Builder
@AllArgsConstructor
public class ResponseDTO {

    private int statusCode;
    private String name;
    private String responseMessage;
}
```

* For this API we are uploading documents, so for that, we have written documents method and passing payload, clientID and tableName calling  Service layer.

```

    public ResponseEntity<ResponseDTO> documents(@PathVariable String tableName, @RequestBody String payload,@PathVariable int clientid){
     ResponseDTO solrResponseDTO= inputDocumentService.addDocuments(tableName, payload, clientid);
        if(solrResponseDTO.getStatusCode()==200){
            return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
        }else{
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
        }

    }

```
 
### How to Upload Documents By Importing  JAR 

* For Upload Documents we are using the service layer. in the service, there is a  documents method which is taking Three parameters which are collectionName, ClientID, and NRT Documents.

*  We are creating  Entity class ResponseDTO with three parameters statusCode, name, responseMessage.

```
@Data
@NoArgsConstructor
@EqualsAndHashCode
@Builder
@AllArgsConstructor
public class ResponseDTO {

    private int statusCode;
    private String name;
    private String responseMessage;
}

```

* For this API we are uploading documents, so for that, we have written document method and passing payload, clientID and tableName calling  Service layer.

```

    public ResponseEntity<ResponseDTO> documents(@PathVariable String tableName, @RequestBody String payload,@PathVariable int clientid){
     ResponseDTO solrResponseDTO= inputDocumentService.addDocument(tableName, payload, clientid);
        if(solrResponseDTO.getStatusCode()==200){
            return ResponseEntity.status(HttpStatus.OK).body(solrResponseDTO);
        }else{
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(solrResponseDTO);
        }

    }

```
