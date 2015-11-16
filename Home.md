package com.tangni.togglelib;

import android.content.Context;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.util.AttributeSet;
import android.view.MotionEvent;
import android.view.View;

public class SlidingToggle extends View {

	private Bitmap bk_bitmap;
	private Bitmap sb_bitmap;
	private Paint mPaint;
	private float downX;
	private int bk_width;
	private int sb_width;
	private boolean isOpen = false;
	public SlidingToggle(Context context, AttributeSet attrs) {
		super(context, attrs);
		
		initBitmap();
		mPaint = new Paint();
		
	}

	//获取自定义控件的图片
	private void initBitmap() {
		//背景图片
		bk_bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.switch_background);
		//滑动开关图片
		sb_bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.slide_button_background);
		//获取背景图片的宽度
		bk_width = bk_bitmap.getWidth();
		//获取滑动开关背景图片的宽度
		sb_width = sb_bitmap.getWidth();
	
	
	}

	public SlidingToggle(Context context) {
		this(context,null);
	}

	@Override
	protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
		//测量控件大小
		setMeasuredDimension(bk_bitmap.getWidth(), bk_bitmap.getHeight());
	}
	
	@Override
	protected void onDraw(Canvas canvas) {
		//绘制控件背景
		canvas.drawBitmap(bk_bitmap, 0, 0, mPaint);
		//绘制滑动开关背景,位置有所点击的位置决定downX
		if (downX < sb_width/2) {
			//没有超出滑块一般的距离,不动
			canvas.drawBitmap(sb_bitmap, 0, 0, mPaint);
		}else if(downX >(bk_width - sb_width/2)){
			//超出界限,停留在刚好覆盖位置
			canvas.drawBitmap(sb_bitmap, bk_width-sb_width, 0, mPaint);
		}else{
			//没有超出界限,停留在点击的位置
			canvas.drawBitmap(sb_bitmap, downX-sb_width/2, 0, mPaint);
		}
	}
	
	//自定义控件触摸事件
	@Override
	public boolean onTouchEvent(MotionEvent event) {
		switch (event.getAction()) {
		case MotionEvent.ACTION_DOWN://按下
			downX = event.getX();
			break;
		case MotionEvent.ACTION_MOVE://移动
			//同样监听X位置的变化
			downX = event.getX();
			break;
		case MotionEvent.ACTION_UP://抬起
			downX = event.getX();
			//判断松开时所处的位置来控制开关的闭合
			if (downX <= bk_width/2) {//&&  isOpen
				downX = 0;
				if( isOpen){
					isOpen = false;
					if (mOnToggleChangedListener != null) {
						mOnToggleChangedListener.setToggleChange(SlidingToggle.this, isOpen);
					}
				}
				
			}else if(downX > bk_width/2 ){//&& !isOpen
				downX = bk_width;
				if(!isOpen){
					isOpen = true;
					if (mOnToggleChangedListener != null) {
						mOnToggleChangedListener.setToggleChange(SlidingToggle.this, isOpen);
					}
				}
			}
			break;

		default:
			break;
		}
		invalidate();//每次按下事件发生,都会触发onDraw()方法
		return true;//自己消费
	}
	
	
	public interface OnToggleChangedListener{
		public void setToggleChange(SlidingToggle stView,boolean flag);
	}
	
	private OnToggleChangedListener mOnToggleChangedListener;
	public void setOnToggleChangedListener(OnToggleChangedListener listener){
		mOnToggleChangedListener = listener;
	}
	
}

