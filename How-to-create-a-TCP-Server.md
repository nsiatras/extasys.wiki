# How to create a TCP Server

***

To create a fair and secure TCP Server using Extasys you should follow the steps below.

**## Step 1 - Include Extasys like a library in our code**

If you don't know how to insert libraries in your project please read this step-by-step guide.


**## Step 2 - Create a class for our server**

Create a new class, which in this example we call TCPServer, and inherit Extasys.Network.TCP.Server.ExtasysTCPServer as bellow.

`public class TCPServer extends Extasys.Network.TCP.Server.ExtasysTCPServer
{
}`


**## Step 3 - Create the constructor of the class TCPServer and add TCPListener**

The Constructor of the class TCPServer in this example takes 8 parameters. You could enter more depending on the needs of the program you are making.
As you see in the example the constructor adds to our Server a listener with message collector who will make use of char 2.
This would say that all messages will be sent by clients, that connects to this server, should be finished with char 2 in order to collect correctly.
Example: HELLO (char2) My Name Is Nikos (char2).

`public class TCPServer extends Extasys.Network.TCP.Server.ExtasysTCPServer
{

    public TCPServer(String name, String description, InetAddress listenerIP, int port, int maxConnections, int connectionsTimeOut, int corePoolSize, int maximumPoolSize)
    {
        super(name, description, corePoolSize, maximumPoolSize);
        try
        {
            // Add listener with message collector.
            this.AddListener("My listener", listenerIP, port, maxConnections, 65535, connectionsTimeOut, 100, ((char) 2));
        }
        catch (Exception ex)
        {
        }
    }
}`


Step 4 - Override methods of ExtasysTCPServer

To make the Server work properly we must ovveride a few methods of ExtasysTCPServer. 
The methods you need to @Override are OnDataReceive, OnClientConnect and OnClientDisconnect and as described below.

`public class TCPServer extends Extasys.Network.TCP.Server.ExtasysTCPServer
{

    public TCPServer(String name, String description, InetAddress listenerIP, int port, int maxConnections, int connectionsTimeOut, int corePoolSize, int maximumPoolSize)
    {
        super(name, description, corePoolSize, maximumPoolSize);
        try
        {
            // Add listener with message collector.
            this.AddListener("My listener", listenerIP, 5000, maxConnections, 65535, connectionsTimeOut, 100, ((char) 2));
        }
        catch (Exception ex)
        {
        }
    }

    @Override
    public void OnDataReceive(TCPClientConnection sender, DataFrame data)
    {
        byte[] reply = new byte[data.getLength() + 1];
        System.arraycopy(data.getBytes(), 0, reply, 0, data.getLength());
        reply[data.getLength()] = ((char) 2);

        this.ReplyToAll(reply, 0, reply.length);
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
}`


End

The example to create a TCP Server is complete. All that remains is to create a new Instance of the Server that the application and we can start. The HRST commands are below.

`TCPServer fTCPServer = new TCPServer("My TCP server", "Example", InetAddress.getByName(jTextFieldTCPServerIP.getText()), Integer.parseInt(jTextFieldTCPServerPort.getText()),
                Integer.parseInt(jTextFieldTCPServerMaxConnections.getText()), Integer.parseInt(jTextFieldTCPServerConnectionsTimeOut.getText()),
                Integer.parseInt(jTextFieldTCPServerCorePoolSize.getText()), Integer.parseInt(jTextFieldTCPServerMaxPoolSize.getText()));
fUpdateStatusActive = true;
fTCPServer.Start();`