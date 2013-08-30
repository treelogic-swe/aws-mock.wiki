All the implemented interfaces are of a small essential subset of Amazon Web Services. 

We have only implemented mock EC2 web service endpoint with the following reqeuest/response: 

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


