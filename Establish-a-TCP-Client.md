The following class is a ready to to run TCP Client. For better understanding take a look at [Extasys Examples](https://github.com/nsiatras/extasys/tree/master/Extasys%20for%20Java%20Examples)

```
public class TCPClient extends Extasys.Network.TCP.Server.ExtasysTCPClient
{

    public TCPClient(String name, String description, InetAddress remoteHostIP, int remoteHostPort, int corePoolSize, int maximumPoolSize)
    {
        super(name, description, corePoolSize, maximumPoolSize);
        try
        {
            super.AddConnector(name, remoteHostIP, remoteHostPort, 10240, ((char) 2));
        }
        catch (Exception ex)
        {
        }
    }
}


Step 4 - Override methods of ExtasysTCPClient

To make the Server work properly we must ovveride a few methods of ExtasysTCPClient. 
The methods you need to @Override are OnDataReceive, OnConnect and OnDisconnect and as described below.

public class TCPClient extends Extasys.Network.TCP.Server.ExtasysTCPClient
{

    public TCPClient(String name, String description, InetAddress remoteHostIP, int remoteHostPort, int corePoolSize, int maximumPoolSize)
    {
        super(name, description, corePoolSize, maximumPoolSize);
        try
        {
            super.AddConnector(name, remoteHostIP, remoteHostPort, 10240, ((char) 2));
        }
        catch (Exception ex)
        {
        }
    }

    @Override
    public void OnDataReceive(TCPConnector connector, DataFrame data)
    {
        System.out.println("Data received: " + new String(data.getBytes()));
    }

    @Override
    public void OnConnect(TCPConnector connector)
    {
        System.out.println("Connected to server");
    }

    @Override
    public void OnDisconnect(TCPConnector connector)
    {
        System.out.println("Disconnected from server");
    }
}
```