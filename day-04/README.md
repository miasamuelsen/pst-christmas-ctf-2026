# Day 4 - Beis64

**Solved**: 5 December 2026

**Category**: Cryptography, Digital Forensics

An elf officer found a txt file that she could not read, so naturally it was handed over to me. 

The subject of the message was "Beis64". Saying it out loud sounded a lot like someone saying Base64 in english. So before even opening the file, I had a pretty good idea of where to start, but what I did not know was how many layers this thing had... 

## Investigation

### Peeling off the Base64

The file `beis.txt` was only 4 kB, and it was one massive block of letters and numbers. Base64 is basically a translator that takes binary data (like an image or an archive) and turns it into plain, "safe" characters so it can be sent as text. 

So the first thing I thought to do was to put all of the text into [CyberChef](https://gchq.github.io/CyberChef/) and use `From Base64`. That gave me a whole lot of weird symbols. 

![Base64 output](screenshots/base64-output.png)

This suggested that the decoded output was binary data instead of directly readable text.

### Finding the file signature

So I knew that the first bytes of a file usually work like a name tag (magic bytes), they can tell you what kind of file it is. That is why I switched the output to `To Hex`. When binary data is shown as text and the computer tries to turn every byte in to a character, it just gives you random symbols (or nothing). Hex shows the actual value of each byte instead. 

My first attempt gave me `55 6e 6b 6e`, which turned out to be the hex for "Unkn", as in "Unknown file type". I had forgotten to turn off the `Detect File Type` operation, so I was looking at the hex of CyberChef's own error message. Ups. 

I fixed it and I then got the real bytes:

![File signature](screenshots/file-signature.png)

I searched for `1F 8B` in Wikipedia's [list of file signatures](https://en.wikipedia.org/wiki/List_of_file_signatures), and it matched **gzip**, which is a compressed file format.

### Unpacking the gzip

Renaming the `.txt` to `.gz` would not have done anything, since the file still contained Base64 text and not the actual gzip data (I gave it a shot...). So I decided to decode it in the terminal and unpack it:

```bash
base64 -d -i beis.txt -o output.gz
file output.gz
gunzip -k output.gz
file output
```

![Terminal output](screenshots/terminal-gunzip.png)

This told me that the gzip file had an original filename stored inside it `ZWdne2p1b`, and that it had a comment. The filename looked like Base64 too, so I decoded it and got `egg{ju`. 

And the unpacked file turned out to be JSON.

![JSON content](screenshots/json-content.png)

```json
{
    "mode": "cbc",
    "key": "686f686f686f6ee56572656a756c 6a61",
    "iv": "cHN0e3N2YXJ0X3Nlbmtlcg==",
    "data": "01abfb534bd3..."
}
```

It looked to me like a recipe for decryption, AES in CBC mode, a key, an IV and the encrypted data. 

### Examining the key and IV

Converting the key from hex gave me `hohohonåerejulja`. 

But there was more to it of course: a space in the middle. An AES key has to be exactly 16, 24 or 32 bytes. If i were to ignore the space, the key consisted of 32 hex characters, which then equals 16 bytes. So the space did not belong there, and I removed it.

I also learned that I had to give CyberChef the key as **hex** and not as text. In the key, `å` is represented by one single byte (`e5`), but if you type it as UTF-8 text it becomes two bytes (`c3 a5`), and suddenly your key is 17 bytes long.

The IV was Base64, and decoding it gave me:

```
pst{svart_senker
```

By this I guessed that the flag would be svart_senker_natten_seg, but I wanted to keep trying to figure it all out. 

### Decrypting

I set up `AES Decrypt` in CyberChef with the key as hex, the IV as Base64 and the data as hex. Or at least that was the plan. My first attempts did absolutely nothing, because both operations were disabled and paused, heh. Then I got `Invalid IV length; got 7 bytes and expected 16 bytes`, because the IV was still set to hex instead of Base64.

But THEN I got it, the output started with `PNG`, a very recognizable file signature. I added `Render Image` and got the second half of the flag:

![Rendered image](screenshots/rendered-image.png)

And I was right about the flag. 

![Flag submission](screenshots/flag-submission.png)

## Reflection

This one had a lot of layers: Base64, gzip, JSON, AES-CBC and finally a PNG. Everything kept lookiing like gibberish until I figured out what it actually was, and the answer was almost always in the first few bytes. I had to read up on some concepts along the way (like IVs and why `å` can ruin the entire key), but I kept digging and reading until I understood what to do and why. 

So the lesson I keep learning is to not trust what things look like blindly. It could be perfect for an attacker to hide malicious code inside Base64 or compressed data, exactly because it looks like harmless text. Being able to peel off the layers and check what is ACTUALLY underneath is a pretty important skill in cybersec. 

## Tools used

- CyberChef
- `base64`, `file` and `gunzip`
- Python (`json.tool`)

## Resources

- [List of file signatures](https://en.wikipedia.org/wiki/List_of_file_signatures) (Wikipedia)
- [RFC 1952 - GZIP file format specification](https://www.rfc-editor.org/rfc/rfc1952)
- [Block cipher mode of operation](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation) (Wikipedia)