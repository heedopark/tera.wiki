# Python 
   * 서버 개발 언어는 파이선(버전 2.7)
      * 버전에 따라 모듈이 달라지기 때문에 동작 확인된 2.7 버전을 사용
   * twisted은 pip 로 업데이트 가능(apt-get과 유사한 프로그램)
-     * 터미널에서 pip install twisted 실행하면 설치된 파이선 모듈 폴더로 복사 설치함
   * www.python.org/downloads/release/python-2715
   * Windows x86-64MSI installer

# 서버 개발 환경
   * 무료 버전인 파이참(pycharm)을 사용
   * 개발 프로젝트는 파이선에서 지원하는 virtualenv 환경(가상화)을 사용
        * IDE pycharm
        * install directory
             * D:\work.heedo\pycharm\PyCharm Community Edition 2018.1.4
        * https://www.jetbrains.com - Community free version
	     * 프로젝트 생성방법
	     * Virtualenv(가상화 환경 – 파이선 버전에 따라 내부적으로 설정)
             * Install module : Pip install twisted (파이참 터미널에서 실행 – 가상화 환경 프로그램이 동작)
	     * Test python for server (run.py)
	     * Test python for client (cli.py)
   * pip 실행시, 터미널은 가상화 환경 프로젝트(파이선 버전 2.7)에서 실행
   * 가상화 환경(디렉토리별 관리)에서 자동으로 사용폴더에 모듈을 설치


# install directory for sample
   * d:/work.heedo/python2.7
   * pip 
        * d:/work.heedo/python2.7/Scripts
	* pip.exe
	* easy_install-2.7.exe
   * Install twisted
	* pip install twisted @~/~/Scripts

# DATABASE - MySQL
   * MySQL 사용가능
	* https://www.mysql.com
	* MySQL on Windows(ver8.0.1) Community MySQL Installer
	* MySQL Workbench
	    * Root password : tera1406ap
	    * +User : tera/link
	    * +User : tera2/link
        * 버전8.0(또는 …)에서 사용자 비밀번호 저장 포맷으로 접속이 안되는 경우가 발생함
            * ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'
            * 수정필요함(커맨드 라인에서 실행)
   * Python Interface 
        * MySQL 접속 모듈을 설치
            * Mysql-python (Non Official Module)
            * https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python
	* 설치방법
	    * Pip install *mysql_driver*
	    * 실행시 오류가 발생하는 경우
                * 데이터베이스 접근 권한 및 사용자 지정에 대한 일반적인 오류입니다.
		* 인터넷 검색으로 대응이 가능합니다.
	* 코드
	    * 데이터베이스 이름 : teralink
	    * 테이블 이름 : base
	    * 사용자 : tera
	    * 비밀번호 : link
		* SQL 문은 
        * Sample code
> insert into base (…) values (…)
>
> dbpool = adbapi.ConnectionPool('MySQLdb', db='teralink', user='tera', passwd='link')
>
> def query(s):
>
>         sql = """INSERT INTO base (num, seq, d1, d2) values ('101', '1001', '1', '2')"""
>
>         d = dbpool.runQuery(sql)


    ## Table(base) 구성 
	* Create : 생성시간
	* Num : 레코드 번호
	* Seq : 데이터 패킷 구분
	* 단, Num, Seq 상세 사양은 추가 확인 필요
        * Sample code
> Select
>
> 	Select * from teralink.base;
>
> Insert
>
> 	Insert into teralink.base (num, seq, d1, d2) values (100, 1000, ‘123’, 4);

