# Memory Layout

The 6502 has a 16-bit wide addressing range. Those 16 address pins are what you would connect your RAMs, ROMs, and IO devices to. As mentioned, for simplicity, we will just say we have 1 65kb RAM connected to all 16 pins.

There are some pre-designated locations/ranges in RAM:

<table>
<tr><td><code>$0000</code>-<code>$00ff</code></td><td>Zero Page</td></tr>
<tr><td><code>$0100</code>-<code>$01ff</code></td><td>Stack</td></tr>
<tr><td><code>$fffa</code>-<code>$fffb</code></td><td><code>IRQ</code> Vector</td></tr>
<tr><td><code>$fffc</code>-<code>$fffd</code></td><td>Reset Vector</td></tr>
<tr><td><code>$fffe</code>-<code>$ffff</code></td><td><code>NMI</code> Vector</td></tr>
</table>

### Zero Page ```$0000```-```$00FF```

The 6502 has dedicated instructions that operate faster and use fewer bytes when accessing here. 

### Stack ```$0100```-```$01FF```

Data is written to and read from this area by combining a $01 high byte with the SP as the low byte, where the SP automatically decrements/increments as data is pushed/pulled.

### Interrupt Vectors ```$fffa```-```$ffff```

These hold 16-bit jump addresses where the processor jumps to when the corresponding interrupt is sent.