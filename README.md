# دليل الماء اليمني
1. أنشئ مشروعًا مجانيًا في supabase.com ثم نفّذ `supabase/schema.sql` في SQL Editor.
2. انسخ `.env.example` إلى `.env.local` وضع `NEXT_PUBLIC_SUPABASE_URL` و`NEXT_PUBLIC_SUPABASE_ANON_KEY` (لا تضع Service Role Key في الواجهة أبدًا).
3. `npm install && npm run dev`
4. للنشر المجاني: ارفع المشروع إلى GitHub، واستورده في vercel.com، وأضف المتغيرين.
5. (جديد) نفّذ أيضًا `supabase/02_storage.sql` لتفعيل رفع الصور.
6. للمدير: أنشئ مستخدمًا من Authentication ثم نفّذ: `insert into admin_users values ('<user-id>');`
7. لاعتماد مورد الآن: من Table Editor غيّر `status` إلى `approved`.
