/*学习目标
1、学会windows应用程序窗口的创建
	设计一个窗口
	确认实际的窗口是否可用
	创建窗口
	显示窗口
2、理解windows系统对于软件的一些响应机制
3、深入学习c语言数据结构中的链表
4、graph device interfacs(GDI)绘制的一些基本原理
5、锻炼逻辑思维能力
*/
//win32需要一个窗口
#include<Windows.h>		      //提供系统的API函数  鲁大师能够够检测电脑硬件信息
#include<mmsystem.h>           //多媒体
#pragma comment(lib,"winmm.lib")//多媒体库
#include<stdlib.h>
#include<time.h>
#define WINDOW_WIDTH 600
#define WINDOW_LONG 600

#define CREATE_ENEMY 101
#define ENEMY_MOVE 102

//敌人 自己  子弹
typedef struct node
{
	int x, y;//坐标

	struct node* pnext;
}ENEMY,MINE,BULLET;
ENEMY* pEnemy = NULL;
MINE* pMine = NULL;
BULLET* pBullet = NULL;
void CreateEnemy();
void ShowEnemy(ENEMY*pHead, HWND hWnd);
void EnemyMove(ENEMY*pHead);
//win32项目的主函数，固定不变
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam);
int WINAPI WinMain(HINSTANCE hInstance,HINSTANCE hprehInstance,LPSTR lpCmdLine,int nShowCmd)
{
	//MessageBox(NULL, L"女生节", L"注意", MB_YESNO);//对话框
	//1、设计一个窗口
	WNDCLASSEX wnd = { 0 };        //定义一个窗口的变量 结构体(类)
	wnd.cbSize = sizeof(WNDCLASSEX);//设置窗口的内存
	wnd.style = CS_HREDRAW | CS_VREDRAW;//风格 水平垂直拉伸
	wnd.hbrBackground = (HBRUSH)GetStockObject(WHITE_BRUSH);//背景颜色
	wnd.cbClsExtra = 0;
	wnd.cbWndExtra = 0;                    //窗口的附加内存为0
	wnd.hCursor = NULL;                   //光标
	wnd.hIcon = NULL;                    //图标
	wnd.hInstance = hInstance;              //实例句柄
	wnd.lpszMenuName = NULL;                //菜单
	wnd.lpszClassName = L"huang";   //窗口的类名称  只能为英文
	wnd.lpfnWndProc = WndProc;              //窗口过程函数指针
	//2、确认设计窗口是否可用
	if (!RegisterClassEx(&wnd))
	{
		return -1;
		}
	//3、创建一个窗口		返回窗口句柄		它的名字 如hWnd
	HWND hWnd=CreateWindow
	(L"huang",L"雷霆战机",WS_OVERLAPPEDWINDOW,//把我们overlappedwindow混合显示在窗口上面
		300,260,WINDOW_WIDTH,WINDOW_LONG,NULL,NULL,hInstance,NULL);//前面两个数坐标，后俩宽高
	//4、显示窗口,更新窗口
	ShowWindow(hWnd, nShowCmd);
	UpdateWindow(hWnd);
	//所有的桌面应用消息都有循环
	//程序要在循环里实现什么
	//不断去接受客户的指令(消息)   并且发送给专门处理的函数
	MSG msg = { 0 };
	while (msg.message!=WM_QUIT)  //z只要客户bu点击退出，程序就执行下去
	{
		if (PeekMessage(&msg, 0, 0,0, PM_REMOVE))//接收
		{
			TranslateMessage(&msg);//翻译消息
			DispatchMessage(&msg);//发送
		}
	}
	return 0;
}
//窗口的过程函数来响应各种动作
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam,LPARAM lParam )
{
	switch (message)
	{
	case WM_TIMER:

		HDC hdc;//窗口
		HDC memdc;//容器
		HBITMAP hBitmap;//图片
		hdc = GetDC(hWnd);
		memdc = CreateCompatibleDC(hdc);
		hBitmap = (HBITMAP)LoadImage(NULL, L"back.bmp", IMAGE_BITMAP, 600, 600, LR_LOADFROMFILE);
		SelectObject(memdc, hBitmap);
		BitBlt(hdc, 0, 0, 600, 600, memdc, 0, 0,SRCCOPY);

		if (wParam == CREATE_ENEMY)//101
		{
			CreateEnemy();
		}
		else if (wParam = ENEMY_MOVE)//102
		{
			EnemyMove(pEnemy);
		}
		//CreateEnemy();
		ShowEnemy(pEnemy,hWnd);
		EnemyMove(pEnemy);
		break;
	case WM_CREATE:
		srand((unsigned int)time(NULL));
		SetTimer(hWnd, CREATE_ENEMY, 1000, NULL);
		SetTimer(hWnd, ENEMY_MOVE, 300, NULL);

		/*SetTimer(hWnd, 1, 500, NULL);
SetTimer(NULL,1,1000,NULL);
NULL 默认是主进程调用
1:计时器的名称；
1000：时间间隔，单位是毫秒；
NULL:使用OnTimer函数*/

		break;
	case WM_LBUTTONDOWN://鼠标左键按下
		mciSendString(L"open ./music/郭易-羊羊顶呱呱.mp3 alias backmusic", 0, 0, 0);//alias别名 mciSendString mp3格式
		mciSendString(L"play backmusic repeat",0,0,0);//0 0 0格式 采样率 数据块的大小，字节
		break;									//L  字符编码体的过程   自适应	不同文字
		 
	case WM_DESTROY:
		PostQuitMessage(0);//关闭程序后需要结束进程
		break;
	}
	return DefWindowProc(hWnd, message, wParam, lParam);
}
//数据上的创建  得到一些低级的x和y
void CreateEnemy()
{
	ENEMY* pNew;
	pNew = (ENEMY*)malloc(sizeof(ENEMY));
	pNew->x = rand() % (WINDOW_WIDTH - 50);
	pNew->y = 0;
	pNew->pnext = NULL;
	if (pEnemy == NULL)
	{
		pEnemy = pNew;
	}
	else
	{
		pNew->pnext = pEnemy;
		pEnemy = pNew;
	}
}
//显示敌机
void ShowEnemy(ENEMY*pHead,HWND hWnd)
{
	HDC hdc;//窗口
	HDC memdc;//容器
	HBITMAP hBitmap;//图片
	hdc = GetDC(hWnd);
	memdc = CreateCompatibleDC(hdc);
	hBitmap = (HBITMAP)LoadImage(NULL, L"123.bmp", IMAGE_BITMAP, 130, 130, LR_LOADFROMFILE);
	SelectObject(memdc, hBitmap);
	while (pHead != NULL)
	{
		BitBlt(hdc,pHead->x,pHead->y,130,130,memdc,0,0,SRCAND);
		BitBlt(hdc, pHead->x, pHead->y, 130, 130, memdc, 0, 0, SRCPAINT);
		pHead = pHead->pnext;
	}
	DeleteDC(memdc);
	ReleaseDC(hWnd, hdc);
	DeleteObject(hBitmap);
}

void EnemyMove(ENEMY*pHead)
{
	while (pHead != NULL)
	{
		pHead->y+= 10;
		pHead = pHead->pnext;
	}
}