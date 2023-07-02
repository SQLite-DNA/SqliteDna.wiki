For Ubuntu 22.04.

## Install developer tools.

```
sudo apt install dotnet-sdk-7.0
sudo apt install clang
sudo apt install libz-dev
sudo apt install git
```

## Build and test SqliteDna.

```
git clone https://github.com/SQLite-DNA/SqliteDna.git
cd ~/SqliteDna
dotnet test
```

TestGenerator, TestSDSIntegration, TestIntegration tests should pass.

## Manually tests in SQLite shell.

```
sudo apt install sqlite3
cd ~/SqliteDna/TestAOT/bin/Debug/net7.0/linux-x64/publish/
sqlite3
.load ./TestAOT
select foo42();
```

Should print 42