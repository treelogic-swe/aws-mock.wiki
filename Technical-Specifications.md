### System Architecture
aws-mock is a language-agnostic Java web application that can be run in any standard servlet container.

It's function is to replicate AWS instances (mocks) that you can use to automatically and quickly test your instances, endpoints and interfaces.

Since all of Amazon's web services expose their API over http protocol, and they provide [WSDL](http://www.w3.org/TR/wsdl) for each service, aws-mock' runs separate servlets as mocks of different AWS endpoints. At the time of writing only EC2 is implemented.

Fully compliant with the official WSDL, aws-mock is compatible with AWS' official SDKs, and can be made compatible with command-line tools and other clients.

Aws-mock is developed on top of a component called cxf-stub - a Java port of request/response data structure defined in WSDL, done by "wsdl2java" tool from [Apache CXF](http://cxf.apache.org/).

The work flow of aws-mock is as follows:

For a single [Query Request](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-query-api.html) from a client, the servlet parses all parameters and picks suitable routes of core logic doing the mock on the server.

It internally organizes a response object with the class provided by cxf-stub and then uses a [marshaller](http://docs.oracle.com/javaee/5/api/javax/xml/bind/Marshaller.html) to produce an XML body which the client recognizes.

With aws-mock, modular mocking and automated testing are incredibly easy with the use of generic components ready for use (cxf-stub, query parser, marshaller etc).


### Implemented Requests and Responses (EC2)
All the implemented interfaces belong to a small essential subset of Amazon Web Services.

We have implemented mock EC2 web service endpoint with the following reqeuest/response:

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
                &nbsp;&nbsp;&nbsp;&nbsp;ImageId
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
                &nbsp;&nbsp;&nbsp;&nbsp;InstanceId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;ImageId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;InstanceType<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;InstanceState<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;DnsName<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;Placement
        </td>
    </tr>
    <tr>
        <td>DescribeInstances</td>
        <td>
            InstanceId.x<br/>
            Version<br/>
            MaxResults<br/>
            NextToken
        </td>
        <td>
            NextToken<br/>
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
                &nbsp;&nbsp;&nbsp;&nbsp;InstanceId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;PreviousState<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;CurrentState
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
        <td>DescribeRouteTables</td>
        <td>
            Version
        </td>
        <td>
            RequestId<br/>
            (Per RouteTable)<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VpcId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;RouteTableId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;AssociationSet
        </td>
    </tr>
    <tr>
        <td>DescribeInternetGateways</td>
        <td>
            Version
        </td>
        <td>
            (Per InternetGateway)<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;InternetGatewayId
        </td>
    </tr>
    <tr>
        <td>DescribeSecurityGroups</td>
        <td>
            Version
        </td>
        <td>
            RequestId<br/>
            (Per SecurityGroup)<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;OwnerId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;GroupName<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;GroupId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VpcId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;IpPermissionSet<br/>
                    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FromPort<br/>
                    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ToPort<br/>
                    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IpProtocol
        </td>
    </tr>
    <tr>
        <td>DescribeVpcs</td>
        <td>
            Version
        </td>
        <td>
            RequestId<br/>
            (Per VPC)<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VpcId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VpcState<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;CidrBlock<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;IsDefault
        </td>
    </tr>
    <tr>
        <td>DescribeVolumes</td>
        <td>
            Version
        </td>
        <td>
            RequestId<br/>
            (Per VolumesSetItem)<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VolumeId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VolumeType<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;Size<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;AvailabilityZone<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;Status<br/>
                   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+(Per attachmentSetItem)<br/>
                   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VolumeId<br/>
                   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InstanceId<br/>
                   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Device<br/>
                   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Status<br/>
        </td>
    </tr>
    <tr>
        <td>DescribeSubnets</td>
        <td>
            Version
        </td>
        <td>
            RequestId<br/>
            (Per Subnet)<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;SubnetId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;State<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;VpcId<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;AvailableIpAddressCount<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;AvailabilityZone<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;DefaultForAz<br/>
                &nbsp;&nbsp;&nbsp;&nbsp;MapPublicIpOnLaunch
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


### Implemented Requests and Responses (Cloudwatch)
All the implemented interfaces belong to a small essential subset of Amazon Web Services.

We have implemented mock Cloudwatch web service endpoint with the following reqeuest/response:

<table>
<thead>
    <th>Interface</th>
    <th>Query Params</th>
    <th>Data in Response</th>
</thead>
<tbody>
    <tr>
        <td>GetMetricStatistics</td>
        <td>
            StartTime<br/>
            EndTime<br/>
            NameSpace<br/>
            Metric Name<br/>
            Statistics (Average, Sample Count) <br/>
            Collection Dimensions <br/>
        </td>
        <td>
           Metric Name<br/> 
           Collection datapoints.
        </td>
    </tr>
</tbody>
</table>
