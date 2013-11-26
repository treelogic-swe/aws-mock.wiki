### System Architecture
'aws-mock' is a Java web application that can be run in any standard servlet container. Since all of Amazon's web services are over http protocol and they provide [WSDL](http://www.w3.org/TR/wsdl) for each service, 'aws-mock' runs separate servlets as mock of different AWS endpoints (EC2 implemented only for now) that conform to the official WSDL. In that way 'aws-mock' is possible to be made compatible to AWS' official SDKs, command-line tools and other clients. 'aws-mock' is developed on top of a component called 'cxf-stub' - a Java port of request/response data structure defined in WSDL, done by "wsdl2java" tool from [Apache CXF](http://cxf.apache.org/) . The work flow of 'aws-mock' is, for a single [Query Request](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-query-api.html) from client, the servlet parses all parameters and picks suitable route of core logic doing the mock on server, and internally organizes a response object with the class provided by 'cxf-stub' and then, produces an XML body by a [marshaller](http://docs.oracle.com/javaee/5/api/javax/xml/bind/Marshaller.html) and finally finishes the interface call by sending the XML body which can be recognized by the client. With the generic components ready (as mentioned above, 'cxf-stub', query parser, marshaller, etc), it will be easier to develop modular mocking of other Amazon services in 'aws-mock'.

### Implemented Requests and Responses (EC2)
All the implemented interfaces are of a small essential subset of Amazon Web Services. 

We have only implemented mock EC2 web service endpoint with the following request/response: 

<table>
<thead>
    <th>Interface</th>
    <th>Query Params</th>
    <th>Data in Response</th>
</thead>
<tbody>
    <tr>
        <td>DescribeImages</td>
        <td>
            Version
        </td>
        <td>
            (Per AMI)<br/>
            ImageId
        </td>
    </tr>
    <tr>
        <td>RunInstances</td>
        <td>
            ImageId<br/>
            InstanceType<br/>
            MinCount<br/>
            MaxCount<br/>
            Version
        </td>
        <td>
            (Per Instance)<br/>
            InstanceId<br/>
            ImageId<br/>
            InstanceType<br/>
            InstanceState<br/>
            DnsName<br/>
            Placement
        </td>
    </tr>
    <tr>
        <td>DescribeInstances</td>
        <td>
            InstanceId.x<br/>
            Version
        </td>
        <td>
            (Per Reservation)<br/>
            ReservationId<br/>
            OwnerId<br/>
            GroupSet<br/>
            &nbsp;&nbsp;&nbsp;+(Per Instance)<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;Version<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;InstanceId<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;ImageId<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;InstanceType<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;InstanceState<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;DnsName<br/>
            &nbsp;&nbsp;&nbsp;&nbsp;Placement
        </td>
    </tr>
    <tr>
        <td>StartInstances</td>
        <td rowspan="3">
            InstanceId.x<br/>
            Version
        </td>
        <td rowspan="3">
            RequestId<br/>
            (Per InstanceStateChange)<br/>
            InstanceId<br/>
            PreviousState<br/>
            CurrentState
        </td>
    </tr>
    <tr>
        <td>
            StopInstances
        </td>
    </tr>
    <tr>
        <td>
            TerminateInstances
        </td>
    </tr>
    <tr>
        <td>(Unimplemented Interface)</td>
        <td></td>
        <td>
            Error Code<br/>
            Error Message
        </td>
    </tr>
</tbody>
</table>

