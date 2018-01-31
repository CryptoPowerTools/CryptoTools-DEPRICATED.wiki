coming soon!

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

```C#
[TestMethod]
		public void HasherBasicUsage()
		{
			// Arrange
			string message = "Hash Test";
			string hashSha256Expected = "a091c02972cf73649dcb7ef912ef9ee40071ced5b36cfccb0960e8fa2db3cb5a";

			// Act
			Hasher hasher = new Hasher();
			string hash = hasher.Hash(message);

			// Assert
			Assert.IsTrue(hash.Equals(hashSha256Expected));
		}
```
[TestMethod]
		public void HasherBasicUsage()
		{
			// Arrange
			string message = "Hash Test";
			string hashSha256Expected = "a091c02972cf73649dcb7ef912ef9ee40071ced5b36cfccb0960e8fa2db3cb5a";

			// Act
			Hasher hasher = new Hasher();
			string hash = hasher.Hash(message);

			// Assert
			Assert.IsTrue(hash.Equals(hashSha256Expected));
		}