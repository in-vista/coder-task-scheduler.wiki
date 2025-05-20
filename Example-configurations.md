# Base configuration
The basic construction of a configuration. In this example, two runschemes are present with the first running every hour and the second running every Monday.

```xml
<Configuration>
    <ServiceName>Example service</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>

    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <Type>Continuous</Type>
            <TimeId>1</TimeId>
            <Delay>01:00:00</Delay>
        </RunScheme>
        <RunScheme>
            <Type>Weekly</Type>
            <TimeId>2</TimeId>
            <DayOfWeek>1</DayOfWeek>
            <Hour>02:30:00</Hour>
        </RunScheme>
    </RunSchemes>

    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <Query>
                <![CDATA[
                    INSERT INTO _wts_tests (information)
                    VALUES ((SELECT CONCAT('The WTS ran its hourly runscheme at: ', (SELECT NOW()))))
                ]]>
            </Query>
        </Query>
        
        <Query>
            <TimeId>2</TimeId>
            <Order>2</Order>
            <Query>
                <![CDATA[
                    INSERT INTO _wts_tests (information)
                    VALUES ((SELECT CONCAT('The WTS ran its weekly runscheme at: ', (SELECT NOW()))))
                ]]>
            </Query>
        </Query>
    </Queries>
    
    <HttpApis>
        <HttpApi>
            <TimeId>2</TimeId>
            <Order>1</Order>
            <Url>https://test.test/api/test</Url>
            <Method>Get</Method>
        </HttpApi>
    </HttpApis>
</Configuration>
```

# Configuration with result sets
A configuration that uses result sets to share information between different actions. This example retrieves the IDs of products that are almost out of stock and then sends them via an HTTP Post Request.

```xml
<Configuration>
    <ServiceName>Example service</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <RunScheme>
                <Type>Daily</Type>
                <TimeId>1</TimeId>
                <Hour>00:30:00</Hour>
        </RunScheme>
    </RunSchemes>
    
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>LowStock</ResultSetName>
            <Query>
                <![CDATA[
                    SELECT id
                    FROM products
                    WHERE stock < 10
                ]]>
            </Query>
        </Query>
    </Queries>
    
    <HttpApis>
        <HttpApi>
            <TimeId>1</TimeId>
            <Order>2</Order>
            <Url>https://test.text/api/order</Url>
            <Method>Post</Method>
            
            <Headers>
                <Header>
                    <Name>Accept</Name>
                    <Value>application/json</Value>
                </Header>
            </Headers>
            
            <Body>
                <ContentType>application/json</ContentType>
                <BodyParts>
                    <BodyPart>
                        <Text>{"Company": "Test company", "Products":</Text>
                    </BodyPart>
                    <BodyPart>
                        <Text>{"Id": [{id}]}</Text>
                        <SingleItem>false</SingleItem>
                        <UseResultSet>LowStock.Results</UseResultSet>
                    </BodyPart>
                    <BodyPart>
                        <Text>}</Text>
                    </BodyPart>
                </Bodyparts>
            </Body>
        </HttpApi>
    </HttpApis>
</Configuration>
```

# Configuration with retrieval of products under categories
A configuration that uses a query to retrieve multi-page information from an API and stores the results in the database. As you can see, the 'order' property determines the order of actions to be performed.

```xml
<Configuration>
    <ServiceName>Example service</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <Type>Daily</Type>
            <TimeId>1</TimeId>
            <Hour>00:30:00</Hour>
        </RunScheme>
    </RunSchemes>
    
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>Categories</ResultSetName>
            <Query>
                <![CDATA[
                    SELECT `name`
                    FROM categories
                ]]>
            </Query>
        </Query>
        
        <Query>
            <TimeId>1</TimeId>
            <Order>3</Order>
            <UseResultSet>Products.Results</UseResultSet>
            <Query>
                <![CDATA[
                    INSERT INTO products (id, `name`, price)
                    VALUES([{Body.products[j].id}], [{Body.products[j].name}], [{Body.products[j].price}])
                    ON DUPLICATE KEY UPDATE price = [{Body.products[j].price}]
                ]]>
            </Query>
        </Query>
    </Queries>
    
    <HttpApis>
        <HttpApi>
            <TimeId>1</TimeId>
            <Order>2</TimeId>
            <ResultSetName>Products</ResultSetName>
            <UseResultSet>Categories.Results</UseResultSet>
            <Url><!{CDATA[https://test.test/api/products?category=[{name}]&page=1&pageSize=100]]></Url>
            <Method>Get</Method>
            <SingleRequest>false</SingleRequest>
            <NextUrlProperty>nextPage</NextUrlProperty>
        </HttpApi>
    </HttpApis>
</Configuration>
```

# File/Sitemap generation
## Single sitemap
A configuration that builds the sitemap for a website every midnight. In this example, a query is run for all URLs. Then a file is generated with 3 body parts. The first one is the opening of the XML, the second is a collection of the text for each result in the previous query (the url's), and third is the closing part of the XML.

In this example all values are extracted from the query, if for example the "changefreq" or "priority" is the same for every page this can be done directly in the body part and does not need to be done dynamically.

```xml
<Configuration>
    <ServiceName>Simple sitemap</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User  Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunScheme>
        <Type>Daily</Type>
        <TimeId>1</TimeId>
        <Delay>00:00:00</Delay>
    </RunScheme>

    <Query>
        <TimeId>1</TimeId>
        <Order>1</Order>
        <ResultSetName>Sitemap</ResultSetName>
        <Query>
            <![CDATA[
            SELECT 'https://test.test/' AS url, DATE_FORMAT(NOW(), '%Y-%m-%d') AS lastModified, 'daily' AS changeFrequency, '1.0' AS priority
            UNION ALL
            SELECT 'https://test.test/about/' AS url, DATE_FORMAT(NOW(), '%Y-%m-%d') AS lastModified, 'daily' AS changeFrequency, '1.0' AS priority
            UNION ALL
            SELECT 'https://test.test/docs/' AS url, DATE_FORMAT(NOW(), '%Y-%m-%d') AS lastModified, 'daily' AS changeFrequency, '1.0' AS priority
            ]]>
        </Query>
    </Query>

    <GenerateFile>
        <TimeId>1</TimeId>
        <Order>2</Order>
        <FileLocation>C:/temp/</FileLocation>
        <FileName>sitemap.xml</FileName>
        <Body>
            <ContentType>application/xml</ContentType>
            <BodyParts>
                <BodyPart>
                    <Text>
                        <![CDATA[<?xml version="1.0" encoding="utf-8" standalone="yes"?>
                        <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
                        ]]>
                    </Text>
                </BodyPart>
			
                <BodyPart>
                    <Text>
                        <![CDATA[<url xnkbs="">
                        <loc>[{url}]</loc>
                        <lastmod>[{lastModified}]</lastmod>
                        <changefreq>[{changeFrequency}]</changefreq>
                        <priority>[{priority}]</priority>
                        </url>
                        ]]>
                    </Text>
                    <SingleItem>false</SingleItem>
                    <UseResultSet>Sitemap.Results</UseResultSet>
                </BodyPart>
				
                <BodyPart>
                    <Text><![CDATA[</urlset>]]></Text>
                </BodyPart>
            </BodyParts>
        </Body>
    </GenerateFile>
</Configuration>
```

## Sitemap per language (multiple documents)
A configuration that builds the sitemap every night for a website divided into multiple languages. In this example, a query is run for all languages and language codes. It then generates the corresponding URLs for each result. Then a sitemap document is created for each language with a dynamic name where in the body the second body part incorporates the URLs of the corresponding results. Finally, a sitemap is generated that refers to the different language specific sitemaps.

In this example all values are taken from the query, if for example the "changefreq" or "priority" is the same for each page this can be done directly in the body part and does not need to be done dynamically.
```xml
<Configuration>
    <ServiceName>Simple sitemap</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunScheme>
        <Type>Daily</Type>
        <TimeId>1</TimeId>
        <Delay>00:00:00</Delay>
    </RunScheme>

    <Query>
        <TimeId>1</TimeId>
        <Order>1</Order>
        <ResultSetName>Sitemaps</ResultSetName>
        <Query>
            <![CDATA[
                SELECT 'nl' AS `language`, 'nl-nl' AS languageCode
                UNION ALL
                SELECT 'en' AS `language`, 'us-en' AS languageCode
            ]]>
        </Query>
    </Query>
	
    <Query>
        <TimeId>1</TimeId>
        <Order>2</Order>
        <ResultSetName>SitemapMultipleLanguages</ResultSetName>
        <UseResultSet>Sitemaps.Results</UseResultSet>
        <Query>
            <![CDATA[
                SELECT CONCAT('https://test.test/', [{languageCode}], '/') AS url, DATE_FORMAT(NOW(), '%Y-%m-%d') AS lastModified, 'daily' AS changeFrequency, '1.0' AS priority
                UNION ALL
                SELECT CONCAT('https://test.test/', [{languageCode}], '/about/') AS url, DATE_FORMAT(NOW(), '%Y-%m-%d') AS lastModified, 'daily' AS changeFrequency, '1.0' AS priority
                UNION ALL
                SELECT CONCAT('https://test.test/', [{languageCode}], '/docs/') AS url, DATE_FORMAT(NOW(), '%Y-%m-%d') AS lastModified, 'daily' AS changeFrequency, '1.0' AS priority
            ]]>
        </Query>
    </Query>

    <GenerateFile>
        <TimeId>1</TimeId>
        <Order>3</Order>
        <UseResultSet>Sitemaps.Results</UseResultSet>
        <FileLocation>C:/temp/</FileLocation>
        <FileName>sitemap_[{language}].xml</FileName>
        <SingleFile>false</SingleFile>
        <Body>
            <ContentType>application/xml</ContentType>
            <BodyParts>
                <BodyPart>
                    <Text>
                        <![CDATA[<?xml version="1.0" encoding="utf-8" standalone="yes"?>
                        <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
                        ]]>
                    </Text>
                </BodyPart>
			
                <BodyPart>
                    <Text>
                        <![CDATA[	<url xnkbs="">
                        <loc>[{Results[j].url}]</loc>
                        <lastmod>[{Results[j].lastModified}]</lastmod>
                        <changefreq>[{Results[j].changeFrequency}]</changefreq>
                        <priority>[{Results[j].priority}]</priority>
                        </url>
                        ]]>
                    </Text>
                    <SingleItem>false</SingleItem>
                    <UseResultSet>SitemapMultipleLanguages.Results</UseResultSet>
                    <ForceIndex>true</ForceIndex>
                </BodyPart>
				
                <BodyPart>
                    <Text><![CDATA[</urlset>]]></Text>
                </BodyPart>
            </BodyParts>
        </Body>
    </GenerateFile>
	
    <GenerateFile>
        <TimeId>1</TimeId>
        <Order>4</Order>
        <FileLocation>C:/temp/</FileLocation>
        <FileName>sitemap.xml</FileName>
        <Body>
            <ContentType>application/xml</ContentType>
            <BodyParts>
                <BodyPart>
                    <Text>
                        <![CDATA[<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
                        ]]>
                    </Text>
                </BodyPart>
			
                <BodyPart>
                    <Text>
                        <![CDATA[	<sitemap>
                        <loc>https://test.test/sitemap_[{language}].xml</loc>
                        </sitemap>
                        ]]>
                    </Text>
                    <SingleItem>false</SingleItem>
                    <UseResultSet>Sitemaps.Results</UseResultSet>
                </BodyPart>
				
                <BodyPart>
                    <Text><![CDATA[</sitemapindex>]]></Text>
                </BodyPart>
            </BodyParts>
        </Body>
    </GenerateFile>
</Configuration>
```

# API request with forced index (example: send orders to API)
A configuration that runs every 5 minutes. First, the orders are retrieved from the database. Next, per order the corresponding order lines are retrieved. Finally, an API request is made per order in which the information of the order with corresponding order lines is forwarded.

The HttpApi is output per result in the result set 'Orders'. In the first body part, the Order is used at index `i`, it is replaced by the index of the HttpApi. The second body part is executed per result in 'OrderLines', because `ForceIndex` is set to `true` the index of the HttpApi is used to use only the results of that index. In this example `Results` contains an array `Results` with the rows from the query, here index `j` can be used to go through the different order lines.

```xml
<Configuration>
    <ServiceName>Send orders</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
	
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
	
    <RunSchemes>
        <RunScheme>
            <Type>Continuous</Type>
            <TimeId>1</TimeId>
            <Delay>00:05:00</Delay>
        </RunScheme>
    </RunSchemes>
	
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>Orders</ResultSetName>
            <Query>
                <![CDATA[
                    SELECT 1 AS orderId, "Mark" AS customer
                    UNION
                    SELECT 2 AS orderId, "Alex" AS customer;
                ]]>
            </Query>
        </Query>
		
        <Query>
            <TimeId>1</TimeId>
            <Order>2</Order>
            <ResultSetName>OrderLines</ResultSetName>
            <UseResultSet>Orders.Results</UseResultSet>
            <Query>
                <![CDATA[
                    SELECT CONCAT([{orderId}], '_', 1) AS orderLine, 'Product1' AS product
                    UNION
                    SELECT CONCAT([{orderId}], '_', 2) AS orderLine, 'Product2' AS product
                    UNION
                    SELECT CONCAT([{orderId}], '_', 3) AS orderLine, 'Product3' AS product
                ]]>
            </Query>
        </Query>
    </Queries>
	
    <HttpApis>
        <HttpApi>
            <TimeId>1</TimeId>
            <Order>3</Order>
            <Url>https://localhost:44306/api/Test/orders</Url>
            <Method>Post</Method>
            <SingleRequest>false</SingleRequest>
            <UseResultSet>Orders.Results</UseResultSet>
			
            <Body>
                <ContentType>application/json</ContentType>
                <BodyParts>
                    <BodyPart>
                        <Text>{"OrderId": "[{orderId}]", "Customer": "[{customer}]", "OrderLines":</Text>
                        <UseResultSet>Orders.Results[i]</UseResultSet>
                    </BodyPart>
					
                    <BodyPart>
                        <Text>{"OrderLineId": "[{Results[j].orderLine}]", "Product": "[{Results[j].product}]"}</Text>
                        <SingleItem>false</SingleItem>
                        <UseResultSet>OrderLines.Results</UseResultSet>
                        <ForceIndex>true</ForceIndex>
                        <SingleItem>false</SingleItem>
                    </BodyPart>

                    <BodyPart>
                        <Text>}</Text>
                    </BodyPart>
                </BodyParts>
            </Body>
        </HttpApi>
    </HttpApis>
</Configuration>
```

# Import file and save data to database
## Single file
A configuration that imports products from a file every night and writes them to the database if the import was successful.

```xml
<Configuration>
    <ServiceName>Importeer producten</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <Type>Daily</Type>
            <TimeId>1</TimeId>
            <Delay>00:00:00</Delay>
        </RunScheme>
    </RunSchemes>
    
    <ImportFiles>
        <ImportFile>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>Products</ResultSetName>
            <FilePath>C:\Temp\Import\Products.csv</FilePath>
        </ImportFile>
    </ImportFiles>
    
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>2</Order>
            <UseResultSet>Products.Results</UseResultSet>
            <OnlyWithSuccessState>Products,True</OnlyWithSuccessState>
            <Query>
                <![CDATA[
                    INSERT IGNORE INTO products (id, name, description, price)
                    VALUES ([{Id}], [{Name}], [{Description}], [{Price}]))
                ]]>
            </Query>
        </Query>
    </Queries>
</Configuration>
```

## Multiple files
A configuration that imports multiple files each night and writes each file to the database if the first import was successful.

```xml
<Configuration>
    <ServiceName>Importeer producten</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <Type>Daily</Type>
            <TimeId>1</TimeId>
            <Delay>00:00:00</Delay>
        </RunScheme>
    </RunSchemes>
    
    <ImportFiles>
        <ImportFile>
        	<TimeId>1</TimeId>
            <Order>2</Order>
            <ResultSetName>Products</ResultSetName>
            <UseResultSet>FileNames.Results</UseResultSet>
            <FilePath>C:\Temp\Import\[{fileName}].csv</FilePath>
        </ImportFile>
    </ImportFiles>
    
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>FileNames</ResultSetName>
            <Query>
                <![CDATA[
                    SELECT 'kasten' AS fileName
                    UNION ALL
                    SELECT 'lampen' AS fileName
                    UNION ALL
                    SELECT 'bedden' AS fileName
                ]]>
            </Query>
        </Query>
    	
        <Query>
            <TimeId>1</TimeId>
            <Order>3</Order>
            <UseResultSet>Products.Results</UseResultSet>
            <OnlyWithSuccessState>Products[0],True</OnlyWithSuccessState>
            <Query>
                <![CDATA[
                    INSERT IGNORE INTO products (filename, id, name, description, price)
                    VALUES ({[FilePath}], [{Results[j].Id}], [{Results[j].Name}], [{Results[j].Description}], [{Results[j].Price}]))
                ]]>
            </Query>
        </Query>
    </Queries>
</Configuration>
```

## Multiple files from a directory
A configuration that imports multiple files each night from a directory and writes each file to the database if the first import was successfull. Attention; the `SingleFile` property must be set to `true` in this case otherwise the WTS expects a resultset to use.

```xml
    <ImportFile>
        <TimeId>1</TimeId>
        <Order>1</Order>
        <FileType>CSV</FileType>
        <ResultSetName>CRMImport</ResultSetName>
        <FilePath>C:\diretory_with_files\</FilePath>
        <SingleFile>true</SingleFile>
        <Separator>;</Separator>
        <ProcessedFolder>C:\directory_with_processed_files\processed\</ProcessedFolder>
        <AddSuffixToFileNameAfterProcessing>true</AddSuffixToFileNameAfterProcessing>
    </ImportFile>

    <Query>
        <TimeId>1</TimeId>
        <Order>2</Order>
        <UseResultSet>CRMImport.Results</UseResultSet>
        <Query><![CDATA[

                INSERT INTO importtable (
					title
					) 
                VALUES(
                    [{Results[j].title csv column name can contain spaces}]
                );
                ]]>
        </Query>
    </Query>
```