Various issues and pull requests discussed the simplicity of this library (that is, by default it just renders a standard message to text) and related missing features (such as providing enrichers). As example discussion, see [issue 37](https://github.com/Cimpress-MCP/serilog-sinks-awscloudwatch/issues/37).

The reason for not providing a specific JSON, XML or other custom renderer is that this library is about forwarding logs to cloud watch, and additional dependencies should be avoided for simplicity, single responsibility but also library size perspective.

That said, it's very easy to inject a custom renderer. One example is a JSON renderer. To provide a specific example, below some sample code.

In `Startup.cs`, configure the renderer like this:

```cs
var options = new CloudWatchSinkOptions
{
    LogGroupName = logGroupName,
    TextFormatter = new JsonTextFormatter()
};

AmazonCloudWatchLogs client = new AmazonCloudWatchLogsClient(settings.GetAwsCredentials(), settings.GetRegionEndpoint());
var loggerConfig = new LoggerConfiguration()
    .MinimumLevel.Information()
    .Destructure.AsScalar<JObject>()
    .Destructure.AsScalar<JArray>()
    .Enrich.FromLogContext()
    //.Enrich.WithWhateverOtherData()
    .WriteTo.AmazonCloudWatch(options, client);
```

Create a custom rendering class, for example `JsonTextFormatter.cs`, and base it on the following idea:

```cs
public class JsonTextFormatter : ITextFormatter
{
    // the cached host name which is part of every log message
    private readonly string hostname;

    public JsonTextFormatter()
    {
        hostname = Dns.GetHostName();
    }

    public void Format(LogEvent logEvent, TextWriter textWriter)
    {
        try
        {
            // create the message object
            var message = new
            {
                logEvent.MessageTemplate,
                logEvent.Properties,
                MessageTemplate = logEvent.MessageTemplate.Text,
                RenderedMessage = logEvent.RenderMessage(),
                Level = logEvent.Level.ToString(),
                Exception = logEvent.Exception?.ToString(),
                Hostname = hostname,
            };

            var json = JsonConvert.SerializeObject(message);
            textWriter.Write(json);
        }
        catch (Exception exception)
        {
            try
            {
                var message = new
                {
                    RenderedMessage = "Failed to render log message.",
                    MessageTemplate = logEvent.MessageTemplate.Text,
                    Exception = exception.ToString(),
                };
                var json = JsonConvert.SerializeObject(message);
                textWriter.Write(json);
            }
            catch (Exception ex)
            {
                // fallback to just return the fact that we were unable to render the log message
                textWriter.Write("Unable to render log message. Reason was " + ex);
            }
        }
    }
}
```

Based on above example, it should be straight forward to create additional custom renderers, be it JSON, XML or any other custom format.
