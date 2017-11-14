Welcome to the node wiki!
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
#include<Windows.h>		//提供系统的API函数//鲁大师能够够检测电脑硬件信息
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
		300,260,600,600,NULL,NULL,hInstance,NULL);//前面两个数坐标，后俩宽高
	//4、显示窗口,更新窗口
	ShowWindow(hWnd, nShowCmd);
	UpdateWindow(hWnd);
	//所有的桌面应用消息都有循环
	//程序要在循环里实现什么
	//不断去接受客户的指令(消息)   并且发送给专门处理的函数
	MSG msg = { 0 };
	while (msg.message!=WM_QUIT)  //z只要客户部点击退出，程序就执行下去
	{
		if (PeekMessage(&msg, 0, 0,0, PM_REMOVE))//接收
		{
			TranslateMessage(&msg);//翻译消息
			DispatchMessage(&msg);//发送
		}
	}
	return 0;
}
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam,LPARAM lParam )
{

	return DefWindowProc(hWnd, message, wParam, lParam);
}
