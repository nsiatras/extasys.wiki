The following class is a ready to to run TCP Server. For better understanding take a look at
[Extasys Examples](https://github.com/nsiatras/extasys/tree/master/Extasys%20for%20Java%20Examples)

```java
public class TCPServer extends Extasys.Network.TCP.Server.ExtasysTCPServer
{

    private TCPListener fMyTCPListener;
    private final String fMessageSplitter = "#SPLITTER#";
    private final Charset fCharset = Charset.forName("UTF-8"); // This is the default character set to be used for all TCPListeners

    public TCPServer(String name, String description, InetAddress listenerIP, int port, int maxConnections, int connectionsTimeOut, int corePoolSize, int maximumPoolSize)
    {
        super(name, description, corePoolSize, maximumPoolSize);

        try
        {
            // Add a listener with message collector.
            fMyTCPListener = this.AddListener("My listener", listenerIP, 5000, maxConnections, 8192, connectionsTimeOut, 100, fCharset, fMessageSplitter);
        }
        catch (Exception ex)
        {
        }
    }

    @Override
    public void OnDataReceive(TCPClientConnection sender, DataFrame data)
    {
        try
        {
            // I received data from a client
            String incomingDataStr = new String(data.getBytes(), fCharset);
            //System.out.println("Data received: " + incomingDataStr);

            // Send the incoming data back to the client
            sender.SendData(incomingDataStr + fMessageSplitter);
        }
        catch (ClientIsDisconnectedException | OutgoingPacketFailedException ex)
        {

        }
    }

    @Override
    public void OnClientConnect(TCPClientConnection client)
    {
        // New client connected.
        client.setName(client.getIPAddress()); // Set a name for this client if you want to.
        System.out.println(client.getIPAddress() + " connected.");
        System.out.println("Total clients connected: " + super.getCurrentConnectionsNumber());
    }

    @Override
    public void OnClientDisconnect(TCPClientConnection client)
    {
        // Client disconnected.
        System.out.println(client.getIPAddress() + " disconnected.");
    }
```