`string plainText = "mypassword";`

`var encryted = plainText.ToEncrypt();`
`var decrypted = encryted.ToDecrypt();`

`Console.WriteLine("Plain text value : " + plainText);`
`Console.WriteLine("Encrypted value : " + encryted);`
`Console.WriteLine("Decrypted value : " + decrypted);`
`Console.ReadLine();`