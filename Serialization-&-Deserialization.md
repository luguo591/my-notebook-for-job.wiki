# Unsigned Int 32 bits
0 - 4,294,967,295

# Two's complement Signed Int 32 bits
-2,147,483,648 to 2,147,483,647

1st 0 = positive
1st 1 = negative
all 0 = zero

* Step 1: starting with the absolute binary representation of the number, with the leading bit being a sign bit;[[3]](https://en.wikipedia.org/wiki/Two%27s_complement#cite_note-3)
* Step 2: inverting (or flipping) all bits – changing every 0 to 1, and every 1 to 0, which effectively subtracts the value from -1;
* Step 3: adding 1 to the entire inverted number, ignoring any [overflow](https://en.wikipedia.org/wiki/Integer_overflow). Accounting for overflow will produce the wrong value for the result.

```java
Buf buf
void write(byte b);
void write(byte[] b);

Integer data
```
### Keep Alphabetical order
```java
buf.write((byte) (data >>> 24 ^ 0x80));
buf.write((byte) (data >>> 16));
buf.write((byte) (data >>> 8));
buf.write((byte) data.intValue());
```

```java
  ((buf.read() & 0xFF ^ 0x80) << 24)
| ((buf.read() & 0xFF) << 16)
| ((buf.read() & 0xFF) << 8)
| (buf.read() & 0xFF)
```

### Not Keep
```java
buf.write((byte) (data >>> 24));
buf.write((byte) (data >>> 16));
buf.write((byte) (data >>> 8));
buf.write((byte) data.intValue());
```

```java
  ((buf.read() & 0xFF) << 24)
| ((buf.read() & 0xFF) << 16)
| ((buf.read() & 0xFF) << 8)
| (buf.read() & 0xFF)
```

# Float
IEEE 754

![image](https://github.com/user-attachments/assets/b3044450-25ae-4a25-bfaa-1e236086bccd)

![image](https://github.com/user-attachments/assets/21b4beb1-2708-4e81-bf8c-acb079f6b3c9)

```java
int in = (Float.floatToIntBits((Float) fo));
if (in >= 0) {
    buf[forwardPosition++] = (byte) (in >>> 24 ^ 0x80);
    buf[forwardPosition++] = (byte) (in >>> 16);
    buf[forwardPosition++] = (byte) (in >>> 8);
    buf[forwardPosition++] = (byte) in;
} else {
    buf[forwardPosition++] = (byte) (~ in >>> 24);
    buf[forwardPosition++] = (byte) (~ in >>> 16);
    buf[forwardPosition++] = (byte) (~ in >>> 8);
    buf[forwardPosition++] = (byte) ~ in;
}
```

```java
int i = 0;
if ((buf[forwardPosition] & 0xFF) >= 0x80) {
    i = (((buf[forwardPosition++] & 0xFF ^ 0x80) << 24)
        | ((buf[forwardPosition++] & 0xFF) << 16)
        | ((buf[forwardPosition++] & 0xFF) << 8)
        | buf[forwardPosition++] & 0xFF);
} else {
    i = (((~buf[forwardPosition++] & 0xFF) << 24)
        | ((~buf[forwardPosition++] & 0xFF) << 16)
        | ((~buf[forwardPosition++] & 0xFF) << 8)
        | ~buf[forwardPosition++] & 0xFF);
}
return Float.intBitsToFloat(i);
```

# Bytes
```java
int groupNum = value.length / 8;
int size = (groupNum + 1) * 9;
int reminderSize = value.length % 8;
int remindZero;
if (reminderSize == 0) {
    reminderSize = 8;
    remindZero = 8;
} else {
    remindZero = 8 - reminderSize;
}
for (int i = 0; i < groupNum; i++) {
    System.arraycopy(value, 8 * i, buf, forwardPosition, 8);
    forwardPosition += 8;
    buf[forwardPosition++] = (byte) 255;
}
if (reminderSize < 8) {
    System.arraycopy(value, 8 * groupNum, buf, forwardPosition, reminderSize);
    forwardPosition += reminderSize;
}
for (int i = 0; i < remindZero; i++) {
    buf[forwardPosition++] = 0;
}
buf[forwardPosition++] = (byte) (255 - remindZero);
```

```java
int length = readKeyLength();
if (length > 0) {
    int groupNum = length / 9;
    int reminderZero = 255 - buf[forwardPosition + length - 1] & 0xFF;
    int oriLength = groupNum * 8 - reminderZero;
    byte[] buf = new byte[oriLength];
    int bi = 0;
    buf[bi++] = this.buf[forwardPosition++];
    for (int i = 2; i < length - reminderZero; i++) {
        if (i % 9 != 0) {
            buf[bi++] = this.buf[forwardPosition++];
        } else {
            forwardPosition++;
        }
    }
forwardPosition += reminderZero;
forwardPosition++;
return buf;
```