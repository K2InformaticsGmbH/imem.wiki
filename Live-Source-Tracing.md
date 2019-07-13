# Introdcution
_TBD_
### Trcing time calculation
[`imem_tracer:timestamp/0`](https://github.com/K2InformaticsGmbH/imem/blob/cd46287df1c34a29c4cdbdfd79b771c1a07e08b8/src/imem_tracer.erl#L402-L411) -- used to calculate value of `trace_key` in `ddTarce` table
```erlang
timestamp() ->
    CurTime = imem_datatype:timestamp_to_io(os:timestamp()),
    case os:type() of
        {win32,nt} ->
            <<CurTime/binary, " ",
            (list_to_binary(string:pad(integer_to_binary(
                imem_win32:queryPerformanceCounter(), 16
             ), 12, leading, $0)))/binary>>;
        _ -> CurTime
    end.
```
The format of trace is `DD.MM.YYYY hh:mm:ss.tttttt HHHHHHHHHHHH`. `DD.MM.YYYY hh:mm:ss.tttttt` is calculated with [`imem_datatype:timestamp_to_io(os:timestamp())`](https://github.com/K2InformaticsGmbH/imem/blob/cd46287df1c34a29c4cdbdfd79b771c1a07e08b8/src/imem_datatype.erl#L1196-L1198).
The `HHHHHHHHHHHH` part is a Windows only extension which is `0` padded 12 hexadecimal digits representing the currect **performance counter** (a high resolution (<1us) time stamp) from a Windows OS.

### References
[Win32 `QueryPerformanceCounter` function](https://docs.microsoft.com/en-us/windows/win32/api/profileapi/nf-profileapi-queryperformancecounter)