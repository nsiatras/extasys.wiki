The following class is a ready to to run UDP Client. For better understanding take a look at [Extasys Examples](https://github.com/nsiatras/extasys/tree/master/Extasys%20for%20Java%20Examples)

```
public class UDPClient extends Extasys.Network.UDP.Client.ExtasysUDPClient
{

    private AutoSendMessages fAutoSendMessagesThread;
    public InetAddress fRemoteHostIP;
    public int fRemoteHostPort;

    public UDPClient(String name, String description, int readTimeOut, int corePoolSize, int maximumPoolSize, InetAddress remoteHostIP, int remoteHostPort)
    {
        super(name, description, corePoolSize, maximumPoolSize);
        fRemoteHostIP = remoteHostIP;
        fRemoteHostPort = remoteHostPort;

        // Add a UDP connector to this UDP client.
        // You can add more than one connectors if you need to.
        super.AddConnector("My connector", 10240, 10000);
    }

    @Override
    public void OnDataReceive(UDPConnector connector, DatagramPacket packet)
    {
        System.out.println("Data received: " + new String(packet.getData()));
    }

    public void StartSendingMessages()
    {
        StopSendingMessages();
        fAutoSendMessagesThread = new AutoSendMessages(this);
        fAutoSendMessagesThread.start();
    }

    public void StopSendingMessages()
    {
        if (fAutoSendMessagesThread != null)
        {
            fAutoSendMessagesThread.Dispose();
            fAutoSendMessagesThread.interrupt();
        }
    }
}

class AutoSendMessages extends Thread
{

    private UDPClient fMyClient;
    private boolean fActive = true;

    public AutoSendMessages(UDPClient client)
    {
        fMyClient = client;
    }

    @Override
    public void run()
    {
        int messageCount = 0;
        while (fActive)
        {
            try
            {
                messageCount++;

                String msgToSend = String.valueOf(messageCount);

                fMyClient.SendData(new DatagramPacket(msgToSend.getBytes(), 0, msgToSend.getBytes().length, fMyClient.fRemoteHostIP, fMyClient.fRemoteHostPort));
                Thread.sleep(300);
            }
            catch (Exception ex)
            {
                Dispose();
                fMyClient.StopSendingMessages();
            }
        }
    }

    public void Dispose()
    {
        fActive = false;
    }
}
```